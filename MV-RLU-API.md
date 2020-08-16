### Table of Contents
1. [MV-RLU?](#mv-rlu?)
2. [API Description](#API-Description)
3. [How to use](#how-to-use)

# MV-RLU?
### 기존 Read/Write lock
- read 도중 read 발생 : no block (몇 놈이 동시에 읽든 상관없음)
- write 도중 read 발생 : blocked
- read 도중 write 발생 : blocked
- write 도중 write 발생 : blocked 

### MV-RLU
- read 도중 read 발생 : no block  
- write 도중 read 발생 : no block (read 발생 시점 기준, 가장 최근 commit clock을 가진 노드 값 read)  
- read 도중 write 발생 : blocked 
- write 도중 write 발생 : blocked (하나만 가능. critical section)  

ref (Read/Write lock) : https://ozt88.tistory.com/36, https://kukuta.tistory.com/35  
ref (MV-RLU) : https://youtu.be/nyIIvBR6REg
# API Description
### Initialize / Deinitialize
* for MV-RLU framework  
`int RLU_INIT()` ---- return : 정상 성공시 0.  프로그램 초기에 필요
`void RLU_FINISH()`  : 프로그램 종료 전에 필요

* for POSIX thread  
`mvrlu_thread_struct_t *RLU_THREAD_ALLOC()` 
  self = RLU_THREAD_ALLOC()  
`void RLU_THREAD_INIT(self)`
`void RLU_THREAD_FINISH(self)` 
`void RLU_THREAD_FREE(self)`  

### Lock Functions
`void RLU_READER_LOCK(self)` ---- phread_rwlock_rdlock()  
`void RLU_READER_UNLOCK(self)` ---- pthread_rwlock_unlock()
> MV_RLU와 관련된 것을 읽을때 필수  
  
`int RLU_TRY_LOCK(self, p)` ---- pthread_rwlock_trywrlock().
> p는 기존 p를 복제한 새로운 노드가 됨 (p'라 지칭)  
> 참조값은 복사되어 같지만, 주소값은 다름 (*p=*p', p!=p')   
> ※주의 : *p' 값은 기존과 같지만, *(p'+1)은 다름. 기존 p가 배열이라면 p[0]만 복사되고 나머진 안된다.

`void RLU_ABORT(self)` ---- RLU_TRY_LOCK 과 연달아 쓰임    

### Pointer operations
`void RLU_ALLOC(size)` ---- malloc(size) 
> MV-RLU의 malloc. commit clock이 기록됨
  
`void RLU_FREE(self, p)` ---- free(p)  
> 
`void RLU_ASSIGN_PTR(self, p, q)` ---- p = q  
> 
`int RLU_IS_SAME_PTRS(p, q)` ---- p == q  
> 
`void RLU_DEREF(self, p)` ---- *p  
> p, p', p''...(같은 p지만 commit clock이 다른 애들) 중에서 가장 최근 commit clock을 가진 놈 주소 가져옴  
> ※ Pre-condition : RLU_READER_LOCK 

### Etc
`int RLU_TRY_LOCK_CONST(self, p)`  
`void RLU_PRINT_STATS()` ---- MV-RLU 통계 출력 

source : mv-rlu/include/mvrlu.h  
source : mv-rlu/lib/mvrlu.c

# How to use
RLU 스레드를 미리 만들어두고, 각 스레드를 활용해 일 처리하되 크리티컬 섹션은 Lock 잡는 느낌  
> - 어딜 기준으로 스레드 병렬처리 할지, 
> - 어딜 크리티컬 섹션으로 잡을지, 
> - 해당 크리티컬 섹션을 어떻게 컨트롤 할지 

1. 프로그램 시작 : RLU_INIT()

2. 스레드가 수행할(병렬처리할) 로직 작성법  
     2-1. malloc, free, 포인터 연산은 모두 RLU 함수 사용 
         (RLU_ALLOC, RLU_FREE, RLU_ASSIGN_PTR, RLU_IS_SAME_PTRS, RLU_DEREF)  
     2-1. read  : RLU_READER_LOCK(), RLU_READER_UNLOCK()  
     2-2. write : RLU_TRY_LOCK() -> 실패시 RLU_ABORT()후 재시도(goto문 등).  ※ TRY_LOCK을 MUTEX처럼 사용  
     
3. 스레드 생성 및 삭제  
    3-1. 생성 : RLU_THREAD_ALLOC() -> RLU_THREAD_INIT()  
    3-2. 삭제 : RLU_THREAD_FINSIH() -> RLU_THREAD_FREE()  

3. 프로그램 종료 : RLU_FINISH()

### Example (오름차순 연결리스트에 새로운 원소 삽입)

    // mv-rlu/benchmark/rlu/hash-list.c
    // self는 스레드 (rlu_thread_data_t=mvrlu_thread_struct_t)

    int rlu_list_add(rlu_thread_data_t *self, list_t *p_list, val_t val) {
            int result;
            node_t *p_prev, *p_next;
            val_t v;

    restart:
            RLU_READER_LOCK(self);

            p_prev = (node_t *)RLU_DEREF(self, (p_list->p_head));
            p_next = (node_t *)RLU_DEREF(self, (p_prev->p_next));

            if (p_prev == NULL || p_next == NULL) {
                    perror("NULL from RLU_DEREF");
                    exit(1);
            }

            while (1) {
                    //p_node = (node_t *)RLU_DEREF(self, p_next);
                    v = p_next->val;

                    if (v >= val) {
                            break;
                    }

                    p_prev = p_next;
                    p_next = (node_t *)RLU_DEREF(self, (p_prev->p_next));
            }

            result = (v != val);

            if (result) {
                    if (!RLU_TRY_LOCK(self, &p_prev)) {
                            RLU_ABORT(self);
                            goto restart;
                    }
                    if (!RLU_TRY_LOCK(self, &p_next)) {
                            RLU_ABORT(self);
                            goto restart;
                    }

                    node_t *p_new_node = rlu_new_node();
                    p_new_node->val = val;

                    RLU_ASSIGN_PTR(self, &(p_new_node->p_next), p_next);
                    RLU_ASSIGN_PTR(self, &(p_prev->p_next), p_new_node);
            }

            RLU_READER_UNLOCK(self);

            return result;
    }

# Caution!!
