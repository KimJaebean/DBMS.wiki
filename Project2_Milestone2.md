**Project_2 milestone_2**
=====================
Project 2's Main Object is to Implement a disk based b+ tree supporting a variable length field.    
In milestone_2, I implemented disk-based b+ tree.
1. **int init_db***
2. **int64_t open_table***
3. **int db_insert**
4. **int db_find**
5. **int db_delete**
6. **int shutdown_db**
# int init_db
* Use this function to initialize my database management system.
* In project2, I don't use this function. I initialize my database management system in other functions
# int64_t open_table
```c
int64_t open_table(char *pathname){
    fd = file_open_database_file(pathname);

    header_t header;

    file_read_page(fd, 0, (page_t*)&header);
    header.root_page_num = 0;
   
    file_write_page(fd, 0, (page_t*)&header);

    if(fd < 0)
        return -1;
    return fd;
}
```
* open the database file and do a basic initialization
# db_find
```c
int db_find(int64_t table_id, int64_t key, char *ret_val, uint16_t *val_size){
    header_t header;   
    internal_t node;
    leaf_t leaf;
    pagenum_t next_page_num, leaf_page_num;
    file_read_page(table_id, 0, (page_t*)&header);
    if(header.root_page_num == 0){
        return -1;
    }
        
    leaf_page_num = find_leaf(table_id, key, header.root_page_num);
    file_read_page(table_id, leaf_page_num, (page_t*)&leaf);
    
    for(int i = 0; i<leaf.num_of_keys;i++){
        if(leaf.record[i].key == key){
            memcpy(ret_val, leaf.record[i].value, 112); // check problem
            *val_size = leaf.record[i].size;
            return 0;
        }
    }
    return -1;  
}
```
* Uses db_find to find the record containing input 'key'
* if root page number is 0, then it means there is no root page.
* check the leaf.record[i].key == key to find out matching record
# db_find - find_leaf
```c
pagenum_t find_leaf(uint64_t table_id, int64_t key, pagenum_t root_page_num){
    internal_t root;
    pagenum_t next_page_num = root_page_num;  

    file_read_page(table_id, root_page_num, (page_t*)&root);

    while(!root.is_leaf){
        int i = 0;
        while(i < root.num_of_keys){ 
            if(key >= root.record[i].key)
                i++;
            else
                break;
        }
        
        if(i==0)
            next_page_num = root.left_page_num;
        else
            next_page_num = root.record[i-1].key_page_num;
        
        file_read_page(table_id, next_page_num, (page_t*)&root);
    }
    
    return next_page_num;
}
```
* Uses this function to go into tree
* With the loop, I can reach the leaf page which contains the target key

# db_insert
```c
int db_insert(int64_t table_id, int64_t key, char *value, uint16_t val_size){

    char * insert_value = (char*)malloc(val_size);    
    header_t header;
    leaf_t leaf;
    pagenum_t leaf_page_num;
    
    if(db_find(table_id, key, insert_value, &val_size) == 0){
        free(insert_value);
        return -1;
    }

    file_read_page(table_id, 0, (page_t*)&header);
    if(header.root_page_num == 0){
        start_new_tree(table_id, key, value, val_size);
        free(insert_value);
        return 0;
    }
    
    leaf_page_num = find_leaf(table_id, key, header.root_page_num);

    file_read_page(table_id, leaf_page_num, (page_t*)&leaf);

    if(leaf.num_of_keys < leaf_order ){
        insert_into_leaf(table_id, leaf_page_num, key, value, val_size);
        free(insert_value);
        return 0;
    }
    free(insert_value);
    
    return insert_into_leaf_after_splitting(table_id, leaf_page_num, key, value, val_size);
}
```
* Uses this function to insert input with its size to data file at the right place
* If the inserting value already exists, then stop
* root page number is 0, then make root page
* If page doesn't exceed, just put key in it
* In other case go into insert_into_leaf_after_splitting
## insert_into_leaf_after_splitting
```c
int insert_into_leaf_after_splitting(uint64_t table_id ,pagenum_t leaf_page_num, uint64_t key, char *value, uint16_t val_size){
    leaf_t leaf;
    leaf_t tmp;
    leaf_t new_leaf;
    pagenum_t new_leaf_page_num = file_alloc_page(table_id);

    file_read_page(table_id, new_leaf_page_num, (page_t*)&new_leaf);
    new_leaf.is_leaf = 1;
    
    int insertion_point = 0;

    int i, j;

    file_read_page(table_id, leaf_page_num, (page_t*)&leaf);    
    pagenum_t tmp_page_num = leaf.right_sibling_page_num;
    leaf.right_sibling_page_num = new_leaf_page_num;
    new_leaf.right_sibling_page_num = tmp_page_num;

    new_leaf.parent_page_num = leaf.parent_page_num;

    while(insertion_point < leaf.is_leaf && leaf.record[insertion_point].key < key){
        insertion_point++;
    }

    for(i = 0, j = 0; i<leaf.num_of_keys; i++, j++){
        if ( j == insertion_point)
            j++;
        tmp.record[j].key = leaf.record[i].key;
        tmp.record[j].offset = leaf.record[i].offset - val_size;
        tmp.record[j].size = leaf.record[i].size;
        memcpy(tmp.record[j].value, leaf.record[i].value, 112);
    }
    tmp.record[insertion_point].key = key;
    tmp.record[insertion_point].offset = leaf.record[i].offset - val_size;
    tmp.record[insertion_point].size = val_size;
    memcpy(tmp.record[insertion_point].value, value, 112);
    
    int split = cut(leaf_order);
 
    leaf.num_of_keys = 0;
    for(i=0; i<split; i++){
        leaf.record[i].key = tmp.record[i].key;
        leaf.record[i].offset = tmp.record[i].offset;
        leaf.record[i].size = tmp.record[i].size;
        memcpy(leaf.record[i].value, tmp.record[i].value, 112);
        leaf.num_of_keys++;
    }

    new_leaf.num_of_keys = 0;
    for(i=split ,j=0; i < leaf_order; i++,j++){
        new_leaf.record[j].key = tmp.record[i].key;
        new_leaf.record[j].offset = tmp.record[i].offset;
        new_leaf.record[j].size = tmp.record[i].size;
        memcpy(new_leaf.record[j].value, tmp.record[i].value, 112);
        new_leaf.num_of_keys++;
    }  

    uint64_t split_key = new_leaf.record[0].key;

    file_write_page(table_id, leaf_page_num, (page_t*)&leaf);
    file_write_page(table_id, new_leaf_page_num, (page_t*)&new_leaf);

    return insert_into_parent(table_id, split_key,leaf_page_num, new_leaf_page_num);
}
```
* In here, we divide exceeding page into two pages
* I should allocate new page to divide keys
* Then toss it to insert_into_parent
## insert_into_parent
```c
int insert_into_parent(uint64_t table_id, uint64_t key,pagenum_t leaf_page_num, pagenum_t new_leaf_page_num){
    uint64_t left_index;
    internal_t parent;
    leaf_t leaf;
    
    pagenum_t parent_page_num;


    file_read_page(table_id, leaf_page_num, (page_t*)&leaf);
    parent_page_num = leaf.parent_page_num;
    if(parent_page_num == 0)
        return insert_into_new_root(table_id, key, leaf_page_num, new_leaf_page_num);
    
    left_index = get_left_index(table_id, parent_page_num, leaf_page_num);
    file_read_page(table_id, parent_page_num, (page_t*)&parent);
    
    if(parent.num_of_keys < inter_order-1){
        return insert_into_node(table_id, key, leaf_page_num, new_leaf_page_num, left_index);
    }
    return insert_into_node_after_splitting(table_id, key, leaf_page_num, new_leaf_page_num, left_index);
}
```
* Use this function to connect pages we made before
* If those page don't have parent then insert_into_new_root
* If parent page don't exceed then just insert_into_node
* If exceeds then I have to split parent node and put it in
# insert_into_node_after_splitting
```c
int insert_into_node_after_splitting(uint64_t table_id, uint64_t key,pagenum_t left_page_num,
                                        pagenum_t new_right_page_num, uint64_t left_index){
    int i, j;
    internal_t old_node, new_node, tmp,left;
    pagenum_t old_node_page_num, new_node_page_num;

    file_read_page(table_id, left_page_num, (page_t*)&left);
    old_node_page_num = left.parent_page_num;

    file_read_page(table_id, old_node_page_num, (page_t*)&old_node);

    for(i=0, j=0; i<old_node.num_of_keys; i++, j++){
        if(j == left_index+1)
            j++;
        tmp.record[j].key_page_num = old_node.record[i].key_page_num;
        tmp.record[j].key = old_node.record[i].key;
    }

    tmp.record[left_index+1].key_page_num = new_right_page_num; 
    tmp.record[left_index+1].key = key;

    int split = cut(inter_order);

    new_node_page_num = file_alloc_page(table_id);

    file_read_page(table_id, new_node_page_num, (page_t*)&new_node);
    new_node.is_leaf = 0;
    new_node.left_page_num = tmp.record[split].key_page_num;//?
    new_node.num_of_keys = 0;
    new_node.parent_page_num = old_node.parent_page_num;

    old_node.num_of_keys = 0;

    for(i=0;i<split;i++){
        old_node.record[i].key_page_num = tmp.record[i].key_page_num;
        old_node.record[i].key = tmp.record[i].key;
        old_node.num_of_keys++;
    }   
    uint64_t k_prime = tmp.record[split].key;

    for(++i, j=0; i<inter_order; i++, j++){
        new_node.record[j].key_page_num = tmp.record[i].key_page_num;
        new_node.record[j].key = tmp.record[i].key;
        new_node.num_of_keys++;
    }

    file_write_page(table_id, old_node_page_num, (page_t*)&old_node);
    file_write_page(table_id, new_node_page_num, (page_t*)&new_node);

    internal_t tmp_page;

    for(i=0; i<new_node.num_of_keys;i++){
        file_read_page(table_id, new_node.record[i].key_page_num, (page_t*)&tmp_page);
        tmp_page.parent_page_num = new_node_page_num;
        file_write_page(table_id, new_node.record[i].key_page_num, (page_t*)&tmp_page);
    }
        file_read_page(table_id, new_node.left_page_num, (page_t*)&tmp_page);
        tmp_page.parent_page_num = new_node_page_num;
        file_write_page(table_id, new_node.left_page_num, (page_t*)&tmp_page);
    return insert_into_parent(table_id, k_prime, old_node_page_num, new_node_page_num);
}
``` 
* Does similar function as insert_into_leaf_after_splitting
* This function ends with call insert_into_parent which I called before
* So that I can connect pages
## db_delete
```c
int db_delete(int64_t table_id, int64_t key){
    pagenum_t key_page_num;
    header_t header;
    leaf_t key_page;

    char * tmp_value = (char*)malloc(112);    
    uint16_t tmp_size;

    file_read_page(table_id, 0, (page_t*)&header);
    
    key_page_num =find_leaf(table_id, key, header.root_page_num);

    if(db_find(table_id, key, tmp_value, &tmp_size) != 0)
        return -1;
    
    delete_entry(table_id, header.root_page_num, key_page_num, key);
}
```
* Use this function to find the matching record and delete it if found
* First, check whether the matching record exists using db_find
* Then, go into delete_entry

# delete entry
```c
int delete_entry(uint64_t table_id, pagenum_t root_page_num, pagenum_t key_page_num, uint64_t key){
    header_t header;
    internal_t key_page;
    internal_t parent_page;
    internal_t neighbor_page;
    int neighbor_index;
    int k_prime_index;
    pagenum_t neighbor_page_num;
    int64_t k_prime;
    

    remove_entry_from_node(table_id, key_page_num, key);
    file_read_page(table_id, key_page_num, (page_t*)&key_page);

    file_read_page(table_id, 0, (page_t*)&header);

    if(key_page_num == header.root_page_num)
        adjust_root(table_id, header.root_page_num);

    file_read_page(table_id, key_page_num, (page_t*)&key_page);

    if(key_page.num_of_keys>0)
        return 0;
    
    neighbor_index = get_neighbor_index(table_id, key_page_num);
    
    file_read_page(table_id, key_page.parent_page_num, (page_t*)&parent_page);
    k_prime_index = neighbor_index == -1 ? 0 : neighbor_index;
    k_prime = parent_page.record[k_prime_index].key;
    neighbor_page_num = neighbor_index == -1 ? parent_page.record[1].key_page_num : parent_page.record[neighbor_index].key_page_num;
    int capacity = key_page.is_leaf ? leaf_order : inter_order-1;

    file_read_page(table_id, neighbor_page_num, (page_t*)&neighbor_page);

    if(neighbor_page.num_of_keys + key_page.num_of_keys < capacity)
        coalesce_nodes(table_id, root_page_num, key_page_num, neighbor_page_num, neighbor_index, k_prime, key);
    else
        redistribute_nodes(table_id, root_page_num, key_page_num, neighbor_page_num, 
                                        neighbor_index, k_prime_index, k_prime);
    return 0;
}
```
* Uses this function to remove entry or merge or redistribution if i need
* If neighbor page's keys + key page's keys is under capacity of page, then do coalesce
* else do some redistribution to maintain pages

## Process of Project_2
* I think I successfully finished milestone_1. I did some unit test with it and my api worked well on my disk-based b+tree. Since this was my first programming assignment in CS major, I think I had kind of hard time with this.
```
rootpagenum: 457
32
insert_into_leaf_after_splitting---------
insert_into_parent---------
insert_into_parent---------first
parentpage: 457
insert_into_parent---------second 
left_index: 2
parent.num_of_keys: 30
Insert_into_node---------
key: 7889
db.key: 7547
db.key: 7566
db.key: 7592
db.key: 7607
db.key: 7625
db.key: 7627
db.key: 7629
db.key: 7638
db.key: 7642
db.key: 7645
db.key: 7654
db.key: 7685
db.key: 7691
db.key: 7694
db.key: 7744
db.key: 7748
db.key: 7764
db.key: 7779
db.key: 7794
db.key: 7815
db.key: 7828
db.key: 7829
db.key: 7830
db.key: 7854
db.key: 7856
db.key: 7873
db.key: 7926
db.key: 7927
db.key: 7947
db.key: 7959
couldn't find
rootpagenum: 457
30
```
* I made some test file with files that TAs gave us. I saw that my insertion and find operation works when I test with individual operation. But when I executed with default file that TAs gave me, insertion worked well and find also worked well, but in many case, I couldn't find the key using db_find. Did some a lot of debugging using printf.
* I have to retest and do everything I can do to fix this...! 
* Before starting project_3, I have to fix operations of project2