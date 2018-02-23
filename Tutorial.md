(Under development)
# About IO

IO is a Jupiter satellite (Jupiter Moon), and in the same time the abbreviation of Input/Output.
Library is designed to provide C++ universal input and output with well known industry standard data formats, like: text XML and JSON or binary ASN1 or Google Protocol buffers.

At the moment only XML is implemented. Another data-formats is under construction. 

IO is cross platform and cross compiler C++ 11+ run-time library. At the moment following configuration supported (tested):
Windows 7 and GCC [MSYS2](http://www.msys2.org/)/[MinGW64 MSYS2 distribution](https://mingw-w64.org/doku.php) 
Windows 10 and GCC [MSYS2](http://www.msys2.org/)/[MinGW64 distribution](https://mingw-w64.org/doku.php) 
Windows 7 and GCC [MSYS2](http://www.msys2.org/)/[MinGW64 TDM distribution](http://tdm-gcc.tdragon.net/) 
    

# Building and installing library

IO is a run-time library can be used as static or dynamic (DLL or shared) library. In order to use it, you need to build it first. There are several build options, which were explained in [README.md](https://github.com/incoder1/IO/blob/master/README.md) This section explains preconditions.

## Microsoft Windows with GCC (MinGW64) and MSYS2
Download and install [MSYS2](http://www.msys2.org/) if not yet. Install Gnu Compiler Collection (GCC) as described at  
[MSYS2 documentation](https://github.com/orlp/dev-on-windows/wiki/Installing-GCC--&-MSYS2).

Then install GNU lib-iconv and gnutls-devel packages using pacman, using following commands:

pacman -S pack-config mingw-iconv gnutls-devel 

Now you can build library using GNU make or cmake like described in [README.md](https://github.com/incoder1/IO/blob/master/README.md)

## Microsoft Windows with Microsoft Visual C++ (Visual Studio)

To build library using Microsoft C++ compiler you need Visual Studio or Vistual Studio Build tools version 15 or newer with C++ compiler option installed. Building with nmake described at [README.md](https://github.com/incoder1/IO/blob/master/README.md). 
If you'd like to build with cmake, it is considered to use cmake-gui. 

## Linux/POSIX 
Make sure that you have installed following:
1. GCC with G++ packages, version 4.7 is minimal for C++ 11. It is recommended to use GCC 5 +
2. Development package of GNU TLS library, version 3.0 is minimal required version
3. Check pkg-config package installed

Now you can build with GNU make or CMake as described at  README.md](https://github.com/incoder1/IO/blob/master/README.md). 

# Byte buffer

Byte buffer is dynamic memory array container with uint8_t background data array. Unlike std::vector or another STL containers byte buffer designed especially for input and output operations.  

Difference from std::vector<uint8_t>
Byte buffer is non copyable, but it is movable. E.g you if you need put a buffer a function parameter you should use reference or move reference;
Unlike Vector byte buffer can not extend underlying dynamically allocated memory block. Memory allocation and reallocation is under your direct control; 
Unlike any STL containers all byte buffer method never throws any exceptions, and can be used when exceptions support is off by compiler options;  
Byte buffer have only two iterators position and last. Position is set on the first byte where data can be pushed into, and the last shows on last pointer just after last buffer filled byte. 

Typical usage of byte_buffer:

> std::error_code ec;
> io::byte_buffer buff = io::byte_buffer::allocate(ec, 1024);
> io::check_error_code(ec);
> buff.put(123);
> buff.put("Hello world!");
> buff.put(123.456);
> buff.flip();
> out->write(ec, buff.position.get(), buffer.size() );
> io::check_error_code(ec);

or

> std::error_code ec;
> io::byte_buffer buff = io::byte_buffer::allocate(ec, 1024);
> std::size_t read = in->read(ec, buff.position.get(), buff.capacity() );
> io::check_error_code(ec);
> buff.move(read);
> buff.flip();
> out->write(ec, buff.position.get(), buffer.size() );
> io::check_error_code(ec);


# Generic Input and output interface
## Smart pointer with intrusive reference counting strategy 
## Channels
## Files
## Network Sockets
### SSL and TLS security channels addition
### Unique Resource Identifier (URI) 
## Error handling
### unsafe wrapper template

# Console framework
## UNICODE input and output
### Windows console and UNICODE
## Alternative cin, cout and cerr
## Terminal colors support

# Text 
## Character sets and UNICODE
## Byte Order Mark (BOM) 
## Character sets and converting between different character sets 
## Non cryptographic string hashing
## Constant string
## Save memory with dynamic string pooling 

# XML
## XML Parsing with StAX XML pool API
### Reading XML into POCO classes or raw  C structures structures 
## Writing XML from POCO classes 
### Generating XSD schema from POCO  
