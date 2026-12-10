tooltain used: Bootlin aarch64-linux-gcc

build command: make all

runtimeloader choice: LD_LIBRARY_PATH

export LD_LIBRARY_PATH=.


Which NEEDED entry in hello records its dependency on your library?

 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]


Where is print_message undefined, and where is it defined?

print_message is undefined in hello

   6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
   82: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message

it is defined in libmessage.so

 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
     8: 00000000000005e0    12 FUNC    GLOBAL DEFAULT   11 print_message
    51: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS message.c
    69: 00000000000005e0    12 FUNC    GLOBAL DEFAULT   11 print_message

Which library supplies the C output routine used by message.c?

 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
     8: 00000000000005e0    12 FUNC    GLOBAL DEFAULT   11 print_message
    51: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS message.c
    69: 00000000000005e0    12 FUNC    GLOBAL DEFAULT   11 print_message

it is defined in libc.so

How will the runtime dynamic loader find libmessage.so after the two files are
copied to another machine?

the path to libmessage.so is given in LD_LIBRARY_PATH

I prefer using LD_LIBRARY_PATH as this can be changed without touching the
executable

position independent obbject code is generated with -fPIC
