Byte - 8 bits. Word - collection of bytes.  
  
Big-endian byte ordering - bytes start at 0, order left to right, top to bottom. Words order top to bottom, first address is at 0, if words are 4 bytes long, then the next address is at 4, then 8, etc...  
  
Little-endian - Words are ordered and addressed the same. Bytes are ordered right to left, top to bottom, starting at 0.  
 
When sending data from one computer to another, it is important to know what ordering it has, so that it can be stored correctly even if the new computer has a different ordering scheme.  
  
* **Binary Data** - 0s and 1s. Each 0 1 pair is a bit (Binary digIT). Everything stored on a computer is converted/reduced down to binary. Character sets (Unicode and ASCII) are established number representations of characters that can then be converted into binary. Character encoding states how many bits are used to represent a number (ie: UTF-8, 8 bits are used to represent each character).  
* **Streams** - "sequence of data being moved from one point to the other over time." Breaks large sets of data into smaller chunks and sends them as a stream instead of all at once.  
* **Buffers** - 'Waiting' area (usually in RAM) where data gathers/waits when it is being streamed. 