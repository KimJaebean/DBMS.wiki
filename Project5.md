**Project_5_milestone_1**
=====================
The goal of Project_5_milestone_1 is to implement a lock table to bpt module that manages lock objects of
multiple threads. 
My lock manager should provide:
- Conflict-serializable schedule for transactions
- Strict-2PL
- Deadlock detection (abort the transaction if detected)
- Record-level locking with Shared(S)/Exclusive(X) mode

# About Lock mode (shared & exclusive)
* There are some conditions these two lock has to keep. And with this condition, I made sequence.
![캡처](/uploads/c891547b5840e34ea20cc7f77d5c054c/캡처.PNG)

# deadlock
* 수업에서 들을 때는 구현할 수 있을 것이라고 생각했는데... 막상 직접 구현해보니 좀 많이 어렵다고 느꼈습니다.
* deadlock이 발생하는 원인도 알고 있고 해결 방법도 알고 있는데, 제 코드구현 능력이 부족해서 시간이 더 필요할 것 같습니다.
* Test server에서 segment fault가 계속 떠서 원인을 찾느라 현재 큰그림으로 생각중인 deadlock 코드를 테스트 못하였습니다.
* Project6가 나온 시점에서 Project5를 구현하지 못하면 Project6 를 진행할 수 없다고 생각되서 제 능력 범위 내에서 최선을 다할 생각입니다.

# abort and roll back
* deadlock 부분이 구현이 되야지 어떤 부분에서 deadlock detection 을 해야될지 결정할 수 있을 것 같습니다.
* 현재 생각 중인 그림은 deadlock detection 된 시점에서 타겟이 된 trx을 모두 abort하고 trx_hash_table에서 제거하는 것 입니다.
* abort의 과정에서 기존에 백업해두었던 정보들을 다시 복구하고 buf write를 진행할 예정입니다.
* 아마 lock_acquire 함수의 리턴값으로 abort인지 아닌지를 판단하게 될 것 같습니다.

# Structure
1. **int trx_begin(void)**
2. **int trx_commit(int trx_id)**
3. **int db_find(int64_t table_id, int64_t key, char\* ret_val, uint16_t \* val_size, int trx_id)**
4. **int db_update(int64_t table_id, int64_t key, char\* ret_val, uint16_t * val_size, int trx_id)**
5. **lock_t \* lock_acquire(int64_t table_id, pagenum_t page_id, int64_t key, int trx_id, int lock_mode)**
6. **int lock_release(lock_t * lock_obj)**

# int trx_begin(void)
```c
int trx_begin(){
    pthread_mutex_lock(&trx_table_latch);

    trx_t *trx = (trx_t*)malloc(sizeof(trx_t));
    
    if(trx_id <= 0 ){
        trx_id = 1;
    }
    
    trx->trx_id = trx_id;

    HASH_ADD(hh, trx_table, trx_id, sizeof(int), trx);

    pthread_mutex_unlock(&trx_table_latch);

    trx_id++;

    return trx->trx_id;
}
```
* I allocated memory for trx.
* Using global variable trx_id, i gave transaction different id.
* I initialized trx with information and added to trx_hash table.
* In here, I put mutex to prevent is process

# int trx_commit(int trx_id)
```c
int trx_commit(int trx_id){
    pthread_mutex_lock(&trx_table_latch);

    lock_t* lock;
    trx_t * trx;
    trx_t * find_result;
    
    trx->trx_id = trx_id;
    
    HASH_FIND(hh, trx_table, &trx->trx_id, sizeof(int), find_result);
    lock = find_result->next_lock;
    lock_t* tmp_lock = find_result->next_lock;
    lock_release(lock);

    while(tmp_lock != NULL){
        tmp_lock = tmp_lock->trx_next_lock;
        lock = tmp_lock;
        lock_release(lock);
    }

    HASH_DEL(trx_table, find_result);
    free(find_result);
    pthread_mutex_unlock(&trx_table_latch);

    return trx_id;
}
```
* Find the trx_hash table using trx_id and save it to find_result
* release all of the lock in find_result lock linked list using while loop
* Since everything is commited, I have to Delete hash table

# int db_find(int64_t table_id, int64_t key, char\* ret_val, uint16_t \* val_size, int trx_id)
```c
int db_find(int64_t table_id, int64_t key, char *ret_val, uint16_t *val_size, int trx_id){
    header_t header;   
    internal_t node;
    leaf_t leaf;
    pagenum_t next_page_num, leaf_page_num;
    
    buf_read_page(table_id, 0, (page_t*)&header);
    buf_write_page(table_id, 0, (page_t*)&header);
    if(header.root_page_num == 0){
        return -1;
    }
    
    leaf_page_num = find_leaf(table_id, key, header.root_page_num);
    buf_read_page(table_id, leaf_page_num, (page_t*)&leaf);
    buf_write_page(table_id, leaf_page_num, (page_t*)&leaf);
    
    lock_acquire(table_id, leaf_page_num, key, trx_id, 0);

    printf("leaf_num_of_key: %d\n",leaf.num_of_keys);   
    for(int i=0; i<leaf.num_of_keys; i++){
        printf("db.key: %d\n", leaf.record[i].key);
    }
    printf("-----------------------\n");
    
    for(int i = 0; i<leaf.num_of_keys;i++){
        if(leaf.record[i].key == key){
            memcpy(ret_val, leaf.record[i].value, 112); // check problem
            *val_size = leaf.record[i].size;
            // printf("found key: %d\n",(int)key);
            printf("-----------------------\n");
            return 0;
        }
    }
    return -1;  
}
```
* Since, buffer, trx, lock have mutex, I don't have to add any mutex.
* So, I just call lock_acquire after I get the pagenum of leaf_page_num

# int db_update(int64_t table_id, int64_t key, char\* ret_val, uint16_t * val_size, int trx_id)
```c
int db_update(int64_t table_id , int64_t key, char* values , uint16_t new_val_size , uint16_t* old_val_size , int trx_id){
    header_t header;   
    internal_t node;
    leaf_t leaf;
    pagenum_t next_page_num, leaf_page_num;
    
    buf_read_page(table_id, 0, (page_t*)&header);
    buf_write_page(table_id, 0, (page_t*)&header);
    if(header.root_page_num == 0){
        return -1;
    }
    
    leaf_page_num = find_leaf(table_id, key, header.root_page_num);
    buf_read_page(table_id, leaf_page_num, (page_t*)&leaf);
    buf_write_page(table_id, leaf_page_num, (page_t*)&leaf);
    
    lock_acquire(table_id, leaf_page_num, key, trx_id, 1);


    for(int i=0; i<leaf.num_of_keys; i++){
        if(leaf.record[i].key == key){
            memcpy(leaf.record[i].value, values, 112);
        }
    }
    
    buf_read_page(table_id, leaf_page_num, (page_t*)&leaf);
    buf_write_page(table_id, leaf_page_num, (page_t*)&leaf);

    return 0;
}
```
* I write the value in parameter on leaf_record with matching keys

# lock_t \* lock_acquire(int64_t table_id, pagenum_t page_id, int64_t key, int trx_id, int lock_mode)
```c
lock_t* lock_acquire(int64_t table_id, pagenum_t page_id, int64_t key, int trx_id, int lock_mode) {
  pthread_mutex_lock(&lock_table_latch);

  lock_t* lock = (lock_t*)malloc(sizeof(lock_t));
  trx_t * trx;
  hash_table_t* hash_table_entry = (hash_table_t*)malloc(sizeof(hash_table_t));
  
  trx->trx_id = trx_id;
  lock->con = (pthread_cond_t)PTHREAD_COND_INITIALIZER;

  hash_table_entry->pair.table_id = table_id;
  hash_table_entry->pair.page_id = page_id;

  hash_table_t* find_result;
  HASH_FIND(hh, hash_table, &hash_table_entry->pair, sizeof(pair_t), find_result);

  if(find_result == NULL){ // // No table_id, page_id pair
    // printf("acquire: 1\n");
    hash_table_entry->head = (lock_t*)malloc(sizeof(lock_t));
    hash_table_entry->tail = (lock_t*)malloc(sizeof(lock_t));

    hash_table_entry->head->next = lock;
    hash_table_entry->tail->prev = lock;

    lock->prev = NULL;
    lock->next = NULL;
 
    lock->sentinel = hash_table_entry;

    lock->record_id = key;
    lock->lock_mode = lock_mode;
    lock->lock_status = ACQUIRED;
    lock->owner_trx_id = trx_id;


    pthread_mutex_lock(&trx_table_latch);
    
    trx_t* trx_find_result;

    HASH_FIND(hh, trx_table, &trx->trx_id, sizeof(int), trx_find_result);

    lock->trx_next_lock = trx_find_result->next_lock;
    trx_find_result->next_lock = lock;

    pthread_mutex_unlock(&trx_table_latch);

    HASH_ADD(hh, hash_table, pair ,sizeof(pair_t),hash_table_entry);

    pthread_mutex_unlock(&lock_table_latch);

    return lock;
  }else{ // hash_table pair exists
    hash_table_entry = find_result;

    int x_lock_flag = 0; // check (same record_id, lock type X) 
    lock_t * tmp_lock = NULL;
    tmp_lock = find_result->head->next;
    
    // when given lock_mode is S-LOCk
    if(lock_mode == 0){
      // check where to put lock
      while(tmp_lock != NULL){
        if (tmp_lock->owner_trx_id == trx_id){
          pthread_mutex_unlock(&lock_table_latch);
          
          return tmp_lock;
        }else if(tmp_lock->record_id == key&&tmp_lock->lock_mode == 1){
          x_lock_flag = 1;
          break;
        }
        tmp_lock = tmp_lock->next; 
      }
      
      if(x_lock_flag == 0){
        lock->prev = hash_table_entry->tail->prev; // lock <- new lock
        hash_table_entry->tail->prev->next = lock; // lock -> new lock
        lock->next = NULL; // new lock -> NULL
        hash_table_entry->tail->prev = lock; // new lock <- tail

        lock->sentinel = hash_table_entry;

        lock->record_id = key;
        lock->lock_mode = lock_mode;
        lock->owner_trx_id = trx_id;
        lock->lock_status = ACQUIRED;

        pthread_mutex_lock(&trx_table_latch);
        
        trx_t* trx_find_result;

        HASH_FIND(hh, trx_table, &trx->trx_id, sizeof(int), trx_find_result);

        lock->trx_next_lock = trx_find_result->next_lock;
        trx_find_result->next_lock = lock;

        pthread_mutex_unlock(&trx_table_latch);
        pthread_mutex_unlock(&lock_table_latch);

        return lock;
      }else{ // x_lock_flag == 1
        lock->prev = hash_table_entry->tail->prev; // lock <- new lock
        hash_table_entry->tail->prev->next = lock; // lock -> new lock
        lock->next = NULL; // new lock -> NULL
        hash_table_entry->tail->prev = lock; // new lock <- tail

        lock->sentinel = hash_table_entry;

        lock->record_id = key;
        lock->lock_mode = lock_mode;
        lock->owner_trx_id = trx_id;
        lock->lock_status = WAITING;

        pthread_mutex_lock(&trx_table_latch);
        
        trx_t* trx_find_result;

        HASH_FIND(hh, trx_table, &trx->trx_id, sizeof(int), trx_find_result);

        lock->trx_next_lock = trx_find_result->next_lock;
        trx_find_result->next_lock = lock;

        pthread_mutex_unlock(&trx_table_latch);

        pthread_cond_wait(&lock->con, &lock_table_latch);
        
        pthread_mutex_unlock(&lock_table_latch);

        return lock;
      }
    }else if(lock_mode == 1){ // given lock is LOCK X
      
      int same_lock_flag = 0;
      
      while(tmp_lock != NULL){
        //check with same trx_id
        if(tmp_lock->owner_trx_id == trx_id && tmp_lock->lock_mode == 0){
          tmp_lock->lock_mode == 1;
          return tmp_lock;
        }else if(tmp_lock->owner_trx_id == trx_id && tmp_lock->lock_mode == 1){
          return  tmp_lock;
        }

        // same recorded lock
        if (tmp_lock->record_id == key){
          same_lock_flag = 1;
        }
        tmp_lock = tmp_lock->next; 
      }

      if(same_lock_flag == 1){
        lock->prev = hash_table_entry->tail->prev; // lock <- new lock
        hash_table_entry->tail->prev->next = lock; // lock -> new lock
        lock->next = NULL; // new lock -> NULL
        hash_table_entry->tail->prev = lock; // new lock <- tail

        lock->sentinel = hash_table_entry;

        lock->record_id = key;
        lock->lock_mode = lock_mode;
        lock->owner_trx_id = trx_id;
        lock->lock_status = WAITING;

        pthread_mutex_lock(&trx_table_latch);
        
        trx_t* trx_find_result;

        HASH_FIND(hh, trx_table, &trx->trx_id, sizeof(int), trx_find_result);

        lock->trx_next_lock = trx_find_result->next_lock;
        trx_find_result->next_lock = lock;

        pthread_mutex_unlock(&trx_table_latch);
        pthread_cond_wait(&lock->con, &lock_table_latch);
        
        pthread_mutex_unlock(&lock_table_latch);

        return lock;
      }else{
        lock->prev = hash_table_entry->tail->prev; // lock <- new lock
        hash_table_entry->tail->prev->next = lock; // lock -> new lock
        lock->next = NULL; // new lock -> NULL
        hash_table_entry->tail->prev = lock; // new lock <- tail

        lock->sentinel = hash_table_entry;

        lock->record_id = key;
        lock->lock_mode = lock_mode;
        lock->owner_trx_id = trx_id;
        lock->lock_status = ACQUIRED;

        pthread_mutex_lock(&trx_table_latch);
        
        trx_t* trx_find_result;

        HASH_FIND(hh, trx_table, &trx->trx_id, sizeof(int), trx_find_result);

        lock->trx_next_lock = trx_find_result->next_lock;
        trx_find_result->next_lock = lock;

        pthread_mutex_unlock(&trx_table_latch);

        pthread_mutex_unlock(&lock_table_latch);

        return lock;
      }
    }
  }
}
```

# int lock_release(lock_t * lock_obj)
```c
int lock_release(lock_t* lock_obj){
  pthread_mutex_lock(&lock_table_latch);
  
  lock_t*tmp_lock = NULL;
  int first_lock_flag = -1;
  int tmp_record = -1;

  if(lock_obj->sentinel->head == NULL){
    // printf("release: 1\n");
    pthread_mutex_unlock(&lock_table_latch);
    return -1;
  }else if(lock_obj->sentinel->head->next == lock_obj->sentinel->tail->prev){
    // printf("release: 2\n");
    lock_obj->sentinel->head->next = NULL;
    lock_obj->sentinel->tail->prev = NULL;

    HASH_DEL(hash_table, lock_obj->sentinel);
    
    free(lock_obj->sentinel->head);
    free(lock_obj->sentinel->tail);
    free(lock_obj->sentinel);
  }else{
    tmp_lock = lock_obj;
    lock_obj->prev->next = lock_obj->next;
    lock_obj->next->prev = lock_obj->prev;
    
    while(tmp_lock != NULL){
          if(tmp_lock->lock_status == WAITING && tmp_lock->lock_mode == 0){
            tmp_lock->lock_status == ACQUIRED;

            tmp_record = tmp_lock->record_id;

            pthread_cond_signal(&(tmp_lock->con));
            first_lock_flag = 0;
          }else if(tmp_lock->lock_status == WAITING && tmp_lock->lock_mode == 1){
            tmp_lock->lock_status == ACQUIRED;
            pthread_cond_signal(&(tmp_lock->con));
            
            free(lock_obj);
            pthread_mutex_unlock(&lock_table_latch);
            return 0;
          }

          if(first_lock_flag == 0){
            while(tmp_lock != NULL){
              if(tmp_lock->lock_mode ==1 && tmp_lock->record_id == tmp_record){
                break;
              }else if(tmp_lock->lock_status == WAITING && tmp_lock->lock_mode == 0 && tmp_lock->record_id == tmp_record){
                tmp_lock->lock_status = ACQUIRED;
                pthread_cond_signal(&(tmp_lock->con));
              }
              tmp_lock = tmp_lock->next; 
            }
            break;
          }
      tmp_lock = tmp_lock->next; 
    }
  }
  free(lock_obj);
 
  pthread_mutex_unlock(&lock_table_latch);

  return 0;
}
```