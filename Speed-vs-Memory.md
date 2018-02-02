The `Sys::ProcTable.ps` method provides two different ways to read processes - with a block, or without a block.

## With a block

This approach reads one record at a time and yields it to the block. It is slower, but memory efficient.

`Sys::ProcTable.ps{ |process| ... }`

## Without a block

This approach reads everything into memory and then hands it to you as an array. It is faster, but can potentially consume quite a bit of memory.

`Sys::ProcTable.ps.each{ |process| ... }`