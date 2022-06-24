**Project_3**
=====================
The goal of Project_3 is to implement an in-memory buffer manager for 
caching on-disk pages.
1. **int buf_init**
2. **int buf_open_database_file**
3. **pagenum_t buf_alloc_page**
4. **void buf_free_page**
5. **void buf_read_page**
6. **void buf_write_page**
7. **void buf_close_database_file**
# Initalize global variable
```c
buffer_t * buf_pool = NULL;
buf_control_t * buf_control = NULL;

int buf_size_num = 0;
int left_buf = 0;
```
* Use buf_pool for buffer entries and buf_control for linked list 'head', 'tail'
* buf_size_num is a number of buf entries
* left_buf to check number of left buf entries 

# int buf_init
```c
int buf_init(int num_buf){
    buf_pool = (buffer_t*)malloc(sizeof(buffer_t)*num_buf);
    
    buf_size_num = num_buf;
    left_buf = num_buf;

    for(int i=0; i<num_buf; i++){
        buf_pool[i].frame = (page_t*)malloc(sizeof(page_t));
        buf_pool[i].table_id = -1;
        buf_pool[i].buffer_index = i;
        buf_pool[i].page_num = -1;
        buf_pool[i].is_dirty = 0;
        buf_pool[i].is_pinned = 0;
        buf_pool[i].prev = -1;
        buf_pool[i].next = -1;
    }

    buf_control = (buf_control_t*)malloc(sizeof(buf_control_t)*2);
    buf_control[start].buffer_index = -2;
    buf_control[start].next = -1;
    buf_control[start].prev = -1;

    buf_control[end].buffer_index = -3;
    buf_control[end].next = -1;
    buf_control[end].prev = -1;

    return 0;
}
```
* In buf_init, I allocate memory for buf_pool and buf_control
* Initialized buf_pool and buf_control
* And set up the value of buf_size_num, left_buf

# int buf_open_database_file
```c
int buf_open_database_file(const char* pathname){
    fd = file_open_database_file(pathname);
               
    return fd;
}
```
* Since there was no error with opening database file, I didn't touch open database file

# pagenum_t buf_alloc_page
```c
pagenum_t buf_alloc_page(int fd){ 
    pagenum_t alloc_page_num;
    header_t tmp;
    int i = 0;

    alloc_page_num = file_alloc_page(fd);
    for(i=0; i< buf_size_num; i++){
        if(buf_pool[i].page_num == 0){
            file_read_page(fd, 0, buf_pool[i].frame);
            break;
        }
    }
    return alloc_page_num;
}

```
* My file_alloc_page api does everything inside function, so all I have to do is
just allocate page and find buffer entry with header page and overwrite on it

# void buf_free_page
```c
void buf_free_page(int fd,pagenum_t pagenum){
    file_free_page(fd, pagenum);
}
```

# void buf_read_page
```c
void buf_read_page(int fd, pagenum_t pagenum, page_t* dest){
    int i = 0;
    int buffer_index = 0;
    int prev_buf=0, next_buf=0, start_next=0;
    page_t* tmp_page;
    for(i=0; i<buf_size_num;i++){
        if(buf_pool[i].table_id == fd && buf_pool[i].page_num == 0 && pagenum == 0 ){
            
            memcpy(dest, buf_pool[i].frame, sizeof(page_t));

            return;
        }                
    }

    for(i=0; i<buf_size_num;i++){
        if(buf_pool[i].table_id == fd && buf_pool[i].page_num == pagenum ){
            buf_pool[i].is_pinned += 1;

            memcpy(dest, buf_pool[i].frame, sizeof(page_t));

            return;
        }                
    }
    if(left_buf != 0){
        for(i=0; i<buf_size_num;i++){
   
            if(buf_pool[i].table_id == -1 && buf_pool[i].page_num == -1 ){
                buf_pool[i].table_id = fd;
                buf_pool[i].page_num = pagenum;
                buf_pool[i].is_pinned += 1;

                if(i==0){ 
                    buf_control[start].next = buf_pool[i].buffer_index;
                    buf_control[end].prev = buf_pool[i].buffer_index;

                    buf_pool[i].prev = buf_control[start].buffer_index;
                    buf_pool[i].next = buf_control[end].buffer_index;
                }else{
                    buf_pool[i-1].prev = buf_pool[i].buffer_index;
                    
                    buf_pool[i].next = buf_pool[i-1].buffer_index;
                    buf_pool[i].prev = buf_control[start].buffer_index;                  
                    
                    buf_control[start].next = buf_pool[i].buffer_index;
                }
                left_buf -= 1; 

                file_read_page(fd, pagenum, buf_pool[i].frame);
                memcpy(dest, buf_pool[i].frame, sizeof(page_t));
                
                return;                
            }
        }     
    }else{
        buffer_index = buf_control[end].prev;
        i = 0;

        int flag = 0;
        while(1){
            for(int j=0; j<buf_size_num; j++){
                if(buf_pool[j].is_pinned == 0){
                    flag = 1;
                    break;
                }
            }
            if(flag == 1)
                break;
        }

        while(buf_pool[buffer_index].is_pinned >= 1 && i<buf_size_num){ 
            buffer_index = buf_pool[buffer_index].prev;
            i++;
        }

        prev_buf = buf_pool[buffer_index].prev;
        next_buf = buf_pool[buffer_index].next;

        buf_pool[prev_buf].next = buf_pool[buffer_index].next;
        buf_pool[next_buf].prev = buf_pool[buffer_index].prev;

        start_next = buf_control[start].next;
        
        buf_control[start].next = buf_pool[buffer_index].buffer_index;
        buf_pool[start_next].prev = buf_pool[buffer_index].buffer_index;

        buf_pool[buffer_index].next = buf_pool[start_next].buffer_index;
        buf_pool[buffer_index].prev = buf_control[start].buffer_index;

        if(buf_pool[buffer_index].is_dirty == 1){
            file_write_page(fd, buf_pool[buffer_index].page_num, buf_pool[buffer_index].frame);
            buf_pool[buffer_index].is_dirty = 0;
        }
 
        buf_pool[buffer_index].table_id = fd;
        
        buf_pool[buffer_index].page_num = pagenum;
        buf_pool[buffer_index].is_pinned += 1; 

        file_read_page(fd, pagenum, buf_pool[buffer_index].frame);
        memcpy(dest, buf_pool[buffer_index].frame, sizeof(page_t));

        return;
    }
}
```
* 1. Check whether the needed pagenum is in buffer entries
* If there are matching page, then just copy the page data
* 2-1. If there are left pages then read pagenum from disk and store other data in buf_pool
* 2-2. If there is no left_buf available, then wait until one of the buf_pool's pin is 0.
* When we get the buffer_index of that buf_pool, put that buf_pool to the head of linked list. So that this system adheres to LRU Policy
* 3. If buf_pool[buffer_index] is dirty, then write that page to disk

# void buf_write_page
```c
void buf_write_page(int fd, pagenum_t pagenum, const page_t* src){
    for(int i=0; i<buf_size_num; i++){
        if(buf_pool[i].table_id == fd && buf_pool[i].page_num == 0 && pagenum == 0){
            memcpy(buf_pool[i].frame, src, sizeof(page_t));
            file_write_page(fd, 0, src);
            return;
        }
    }
    for(int i=0; i<buf_size_num; i++){
       
        if(buf_pool[i].table_id == fd && buf_pool[i].page_num == pagenum ){
            
            buf_pool[i].is_dirty = 1;
            
            buf_pool[i].is_pinned -= 1; 
            
            memcpy(buf_pool[i].frame, src, sizeof(page_t));
            return;
        }
    }
}
```
* If the needed pagenum is 0, it means it is header, so I just memcpy, and write data
to disk.
* I don't need to mark it as dirty or pinned
* If not, I find the pagenum in buf_pool and mark it as dirty and pinned.
* And update the frame in buf_pool

# void buf_close_database_file
```c
void buf_close_database_file(){ 
    for(int i=0; i<buf_size_num;i++){
        file_write_page(fd, buf_pool[i].page_num, buf_pool[i].frame);
        free(buf_pool[i].frame);
    }
    free(buf_pool);
    free(buf_control);
    
    file_close_database_file();
}
```
* I write all the pages in buffer to disk(flush)
* And freed allocated variables
* Then closed DB file