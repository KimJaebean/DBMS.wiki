**Project_4**
=====================
The goal of Project_4 is to implement a lock table module that manages lock objects of
multiple threads. 
caching on-disk pages.
1. **int init_lock_table**
2. **lock_t\* lock_acquire**
3. **int lock_release**

# Structure
```c
struct pair_t
{
  int64_t table_id;
  int64_t key; 
};

struct hash_table_t
{
  pair_t pair;
  lock_t* head;
  lock_t* tail;
  UT_hash_handle hh;
};

struct lock_t {
  lock_t* prev;
  lock_t* next;
  hash_table_t* sentinel;
  pthread_cond_t con;  
};
```
* pair_t to table_id + key structure
* hash_table_t to represent head, tail
* UT_hash_handle to control hash table (uthash.h)
* lock_t to represent lock structure

# init_lock_table
```c
hash_table_t* hash_table = NULL;
pthread_mutex_t lock_table_latch = PTHREAD_MUTEX_INITIALIZER;

int init_lock_table(){
  return 0;
}
```
* I didn't put anything in init_lock_table function
* I couldn't find reason why it gets error when I did
* pthread_mutex_t lock_table_latch;
* lock_table_latch = PTHREAD_MUTEX_INITIALIZER
* So, I just initialized hash_table & lock_table_latch above init_lock_table

# lock_acquire
```c
lock_t* lock_acquire(int64_t table_id, int64_t key) {
  pthread_mutex_lock(&lock_table_latch);

  lock_t* lock = (lock_t*)malloc(sizeof(lock_t));
  hash_table_t* hash_table_entry = (hash_table_t*)malloc(sizeof(hash_table_t));
  
  lock->con = (pthread_cond_t)PTHREAD_COND_INITIALIZER;

  hash_table_entry->pair.table_id = table_id;
  hash_table_entry->pair.key = key;

  hash_table_t* find_result;
  HASH_FIND(hh, hash_table, &hash_table_entry->pair, sizeof(pair_t), find_result);

  if(find_result == NULL){
    // printf("acquire: 1\n");
    hash_table_entry->head = (lock_t*)malloc(sizeof(lock_t));
    hash_table_entry->tail = (lock_t*)malloc(sizeof(lock_t));

    hash_table_entry->head->next = lock;
    hash_table_entry->tail->prev = lock;

    lock->prev = NULL;
    lock->next = NULL;
 
    lock->sentinel = hash_table_entry;

    HASH_ADD(hh, hash_table, pair ,sizeof(pair_t),hash_table_entry);
  }else{
    if(hash_table->head == NULL){
      printf("acquire: 2\n");
      HASH_DEL(hash_table, find_result);

      hash_table_entry->head = (lock_t*)malloc(sizeof(lock_t));
      hash_table_entry->tail = (lock_t*)malloc(sizeof(lock_t));

      hash_table_entry->head->next = lock;
      hash_table_entry->tail->prev = lock;
      
      lock->prev = NULL;
      lock->next = NULL;
      lock->sentinel = hash_table_entry;
      
      HASH_ADD(hh, hash_table, pair ,sizeof(pair_t),hash_table_entry);
    }else{
      // printf("acquire: 3\n");
      hash_table_entry = find_result;
      HASH_DEL(hash_table, find_result);

      lock->prev = hash_table_entry->tail->prev; // lock <- new lock
      hash_table_entry->tail->prev->next = lock; // lock -> new lock
      lock->next = NULL; // new lock -> NULL
      hash_table_entry->tail->prev = lock; // new lock <- tail

      
      HASH_ADD(hh, hash_table, pair ,sizeof(pair_t),hash_table_entry);
      lock->sentinel = hash_table_entry;
      pthread_cond_wait(&lock->con, &lock_table_latch);
    } 
  }
  
  pthread_mutex_unlock(&lock_table_latch);

  return lock;
};
```
* 1. When table_id, key are not in hash table
* 2. When table_id, key are in hash table
* 2-1. When there are no head
* 2-2. When there are head
* I used HASH_ADD & HASH_DEL to manage hash_table
* When new lock is added, then I re-link head and tail of hash_table_entry
* In 2-2, corresponding lock wait until released lock gives signal

# lock_release
```c
int lock_release(lock_t* lock_obj){
  pthread_mutex_lock(&lock_table_latch);
  
  if(lock_obj->sentinel->head == NULL){
    // printf("release: 1\n");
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
    // printf("release: 3\n");
    lock_t* new_head = lock_obj->next;
    lock_obj->sentinel->head->next = new_head;
    lock_obj->prev = NULL;
    
    pthread_cond_signal(&(new_head->con));
  }
  free(lock_obj);
 
  pthread_mutex_unlock(&lock_table_latch);

  return 0;
}
```
* 1. When parameter lock's hash_table_entry doesn't have head
* 2. When parameter lock's hash_table_entry has only one lock
* 3. When parameter lock's hash_table_entry has more than one lock
* In 1, just return -1
* In 2, free the allocated head and corresponding hash_table_entry
* In 3, Make head linked to next lock and send signal to wake up sleeping process


