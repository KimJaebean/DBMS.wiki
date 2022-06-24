**Project_2 milestone_1**
=====================
Project 2's Main Object is to implement disk-based b+tree based on my disk space manager.    
In milestone_1, I designed my own Disk Space Manager APIs.
1. **file_open_database_file**
2. **file_alloc_page**
3. **file_free_page**
4. **file_read_page**
5. **file_write_page**
6. **file_close_database_file**


# Structure of 'file.h'

## Macro
```c
#include <stdint.h>

#define INITIAL_DB_FILE_SIZE (10 * 1024 * 1024)// 10 MiB
#define PAGE_SIZE (4 * 1024)// 4 KiB
```
* INITIAL_DB_FILE_SIZE is size of a database file
* PAGE_SIZE is size of one page
## pagenum_t & page_t
```c
typedef uint64_t pagenum_t;
typedef struct page_t {
	// in-memory page structure
	char page_size[PAGE_SIZE];
}page_t;
```
* pagenum_t : datatype for byte range [0-7]
* page_t : datatype for in-memory page structure 

## header_t
```c
typedef struct header_t {
	pagenum_t first_free_page;
	pagenum_t page_num;
	char reserved[4080];
}header_t;
```
* header_t : datatype for Header Page Format
* byte range [0-7] : Free Page Number
* byte range [8-15] : Number of Pages
* byte range [16-4095] : reserved
## free_t
```c
typedef struct free_t {
	pagenum_t next_page_num;
	char reserved[4088];
}free_t;
```
* free_t : datatype for Free Page Format
* byte range [0-7] : Next Free Page Number
* byte range [8-4095] : reserved
## Declaration of APIs
```c
// Open existing database file or create on if not existed
int file_open_database_file(const char* pathname);

// Allocate an on-disk page from the free page list
pagenum_t file_alloc_page(int fd);

// Free an on-disk page to the free page list
void file_free_page(int fd,pagenum_t pagenum);

// Read an on-disk page into the in-memory page structure(dest)
void file_read_page(int fd, pagenum_t pagenum, page_t* dest);

// Write an in-memory page(src) to the on-disk page
void file_write_page(int fd, pagenum_t pagenum, const page_t* src);

// Stop referencing the database file
void file_close_database_file();
```
# Structure of 'file.cc'
## file_open_database_file
```c
// Open existing database file or create on if not existed
int file_open_database_file(const char* pathname) {
   header_t root;
   pagenum_t free_init_pages_num;
   
   fd = open(pathname, O_RDWR, 0644);
   if(fd!=-1)
      return fd;

   fd = open(pathname, O_RDWR|O_CREAT|O_EXCL , 0644);

   //initialize
   int init_free_num = INITIAL_DB_FILE_SIZE/PAGE_SIZE-1; 
   
   free_t * free_pages;
   free_pages = (free_t*)malloc(sizeof(page_t)*init_free_num);

   root.first_free_page = 0;
   root.page_num = 1;

   root.first_free_page = root.page_num;
   root.page_num = init_free_num+1;

   for(int i = 0; i<(init_free_num); i++){ 
      if(i == (init_free_num-1)){
         free_pages[i].next_page_num = 0; 
         pwrite(fd, (page_t *)&free_pages[i], PAGE_SIZE, PAGE_SIZE*(i+1));
         sync();
         break;
      }
      
      free_pages[i].next_page_num = i+2;  
      pwrite(fd, (page_t *)&free_pages[i], PAGE_SIZE, PAGE_SIZE*(i+1)); 
      sync();
   }

   pwrite(fd, (page_t*)&root, PAGE_SIZE, 0);
   sync();

   free(free_pages);


   return fd;
};
```
* I check whether file exists using **open(pathname, O_RDWR, 0644)**. It returns -1 when the file doesn't exist.   
Then used **'open(pathname, O_RDWR|O_CREAT|O_EXCL , 0644)'** to make a new file.
* Since I got problem with **Segmentation Fault**, I did dynamic memory allocation.   
By initializing 'init_free_num' to INITIAL_DB_FILE_SIZE/PAGE_SIZE-1, I got size of free pages except for header page.
* In for loop, I tried to link free page to free page using **free_pages[i].next_page_num**.   
Right after linking, I writed **data of free_pages[i]** to applicable **on-disk-memory**
* Finally, I write **data of root**(next free page, number of page) to off-set 0

## file_alloc_page
```c
// Allocate an on-disk page from the free page list
pagenum_t file_alloc_page(int fd) {
	
	header_t header_page;
	free_t free_page;
	pagenum_t first_free_page;

    pread(fd, (page_t*)&header_page, PAGE_SIZE, 0);
	sync();

	first_free_page = header_page.first_free_page;
	
	// if next page doesn't exist
	if (first_free_page == 0) {
		pagenum_t init_num = header_page.page_num;

		int tmp = header_page.page_num;

   		free_t * free_pages;
    	free_pages = (free_t*)malloc(sizeof(page_t)*init_num);

   		header_page.first_free_page = header_page.page_num;
   		header_page.page_num += init_num;

    	for(int i = 0; i<(init_num); i++){ 
     		if(i == (init_num-1)){
        	free_pages[i].next_page_num = 0; 
        	pwrite(fd, (page_t *)&free_pages[i], PAGE_SIZE, PAGE_SIZE*(tmp));
        	sync();
       	 	break;
     	 	}
      
			free_pages[i].next_page_num = tmp+1;
			pwrite(fd, (page_t *)&free_pages[i], PAGE_SIZE, PAGE_SIZE*(tmp));
			sync();
			tmp++;      
   		}
		pwrite(fd, (page_t*)&header_page, PAGE_SIZE, 0);

   		free(free_pages);

		first_free_page = header_page.first_free_page;
	}

    pread(fd, (page_t*)&free_page, PAGE_SIZE, PAGE_SIZE*(first_free_page));
	sync();
	header_page.first_free_page = free_page.next_page_num;
    pwrite(fd, (page_t*)&header_page, PAGE_SIZE, 0);
	sync();
	return first_free_page;
};
```
* First, get data of header page to check whether the **first_free_page** is 0.   
If **first_free_page** is **0**, then it means there are no free pages to allocate.
* So, If first_free_page is 0, I should extend my database size as double of existing size.    And process of extending db file is similar with code when I initialize database file.
* When header file is ready, I cut off the connection between **Last IN** two free pages and connected later one of **header page
* Then, I return new page #

## file_free_page
```c
// Free an on-disk page to the free page list
void file_free_page(int fd, pagenum_t pagenum) {
	header_t header_page;
	free_t free_page;

    pread(fd, (page_t*)&header_page, PAGE_SIZE, 0);
	sync();

	free_page.next_page_num = header_page.first_free_page;
	header_page.first_free_page = pagenum;

	pwrite(fd, (page_t*)&header_page, PAGE_SIZE, 0);
	sync();
	pwrite(fd, (page_t*)&free_page, PAGE_SIZE, pagenum*PAGE_SIZE);
	sync();
};
```
* To free an on-disk page, I put value of header.first_free_page to make free_page point the page which header was pointing     and connected **header page** with **on-disk-page_offset** which is location of free_page
* I wrote updated data(**header_page, free_page**) to on-disk-memory

## file_read_page
```c
// Read an on-disk page into the in-memory page structure(dest)
void file_read_page(int fd, pagenum_t pagenum, page_t* dest) {
	pread(fd, dest, PAGE_SIZE, pagenum * PAGE_SIZE);
	sync();
};
```
* Function **pread** is **(read() + lseek()).** 
* It **reads n-byte into buf from fd at the given position offset**.
* I did sync() after pread to synchronize disk and memory pages.

## file_write_page
```c
// Write an in-memory page(src) to the on-disk page
void file_write_page(int fd, pagenum_t pagenum, const page_t* src) {
	pwrite(fd, src, PAGE_SIZE, pagenum * PAGE_SIZE);
	sync();
};
```
* Function **pwrite** is **(write() + lseek()).** 
* It **write n-bytes of buf to fd at the given position offset**.
* I did sync() after pwrite to synchronize disk and memory pages.
# Unittest
##
```c
TEST(FileInitTest, HandlesInitialization) {
  int fd;                                 // file descriptor
  std::string pathname = "init_test111.db";  // customize it to your test file
  pagenum_t allocated_page, allocated_page2, freed_page;
  header_t header;
  free_t tmp;
  // Open a database file
  fd = file_open_database_file(pathname.c_str());

  // Check if the file is opened
  ASSERT_TRUE(fd > 0);  // change the condition to your design's behavior

  // Check the size of the initial file
  file_read_page(fd, 0 ,(page_t*)&header);
  int num_pages = header.page_num/* fetch the number of pages from the header page  2560 */;
  EXPECT_EQ(num_pages, INITIAL_DB_FILE_SIZE / PAGE_SIZE)
      << "The initial number of pages does not match the requirement: "
      << num_pages;

  // to check open_database initialize
  file_read_page(fd, 4, (page_t*)&tmp);
  EXPECT_EQ(tmp.next_page_num, 5) ;
```
* **EXPECT_EQ(num_pages, INITIAL_DB_FILE_SIZE / PAGE_SIZE)** : To check my db file initialization success
* EXPECT_EQ(tmp.next_page_num, 5) : To check my db file initialization success (more specific) 
```c
// Allocate the pages
  
  allocated_page = file_alloc_page(fd);
  EXPECT_EQ(allocated_page,1);

  file_read_page(fd, 0, (page_t*)&header);
  EXPECT_EQ(header.first_free_page,2);

  allocated_page2 = file_alloc_page(fd);
  EXPECT_EQ(allocated_page2,2);

  file_read_page(fd, 0, (page_t*)&header);
  EXPECT_EQ(header.first_free_page,3);

  // to test free page
  file_free_page(fd, allocated_page);
  file_read_page(fd, 0, (page_t*)&header);
  EXPECT_EQ(header.first_free_page, 1);

  file_free_page(fd, allocated_page2);
  file_read_page(fd, 0, (page_t*)&header);
  EXPECT_EQ(header.first_free_page, 2);

```
* I executed file_alloc_page to see return of file_alloc_page works well.
* I also checked header.first_free_page to see my **file_read_page** and **file_write_page**
* Without testing **file_read_page** and **file_write_page**, I can know that these two function works well   
since my two functions consists of (pread/pwrite + sync)
* I freed twice to see whether **file_free_page** works well with given parameters
```c
  // to test extend_func
  pagenum_t tmp2 = 0;
  for (int i = 0; i < 2558; i++)
  {
    tmp2 = file_alloc_page(fd);
  }
  file_read_page(fd, 0, (page_t*)&header);
  EXPECT_EQ(header.first_free_page,2559);

  //end of db
  tmp2 = file_alloc_page(fd);
  file_read_page(fd, 0, (page_t*)&header);
  EXPECT_EQ(tmp2, 2559);
  EXPECT_EQ(header.first_free_page,0);
  EXPECT_EQ(header.page_num, 2560);

  // // extend
  tmp2 = file_alloc_page(fd);
  file_read_page(fd, 0, (page_t*)&header);
  EXPECT_EQ(tmp2, 2560);
  EXPECT_EQ(header.first_free_page,2561);
  EXPECT_EQ(header.page_num, 5120);
  
  tmp2 = file_alloc_page(fd);
  file_read_page(fd, 0, (page_t*)&header);
  EXPECT_EQ(tmp2, 2561);
  EXPECT_EQ(header.first_free_page,2562);
  EXPECT_EQ(header.page_num, 5120);

  tmp2 = file_alloc_page(fd);
  file_read_page(fd, 0, (page_t*)&header);
  EXPECT_EQ(tmp2, 2562);
  EXPECT_EQ(header.first_free_page,2563);
  EXPECT_EQ(header.page_num, 5120);
```
* To double check my **file_alloc_page**(when next file doesn't exist), I extend the db file size by keep using **file_alloc_page**
* Once I extend the db file, I could see my header's first_free_page and page_num growing up.