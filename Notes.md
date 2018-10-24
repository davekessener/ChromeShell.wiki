Core:
- code [ROM]
  - multiple segregated modules/functions
- imports (dynamic + static)
- exports
- stack
- local memory
  - read+write
  - stack-like:
    - "reserve [n]" (SP += n)
    - "release [n]" (SP -= n)
  - random access:
    - i32.write a   (local[(SP-a) % 4][(SP-a) / 4] = pop())
    - i32.read a    (push(local[(SP-a) % 4][(SP-a) / 4]))
- global memory
  - read+write
  - no SP
- ports (I/O)
- interrupt queue

calling a dynamic imported function uses the current local
memory + stack with the remote global memory + ports

function calling by index (imported + local); reserve/release
happens automatically
