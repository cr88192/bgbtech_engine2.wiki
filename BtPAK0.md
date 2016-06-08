Motivations:
* PAK doesn't allow data compression.
** Simple format, few features.
* ZIP will tend to involve a lot of extra "busywork"
** Its design will tend to result in using multiple redundant copies of data.
** Its central directory is expensive to process into an efficient form.


Possible Thoughts:
* Header and Central Directory.
* Files may be stored together in shared chunks.
** Contents within chunks is typically loaded together.
** Compression will be applied per-chunk, not per-file.
** Chunks and other image-level structures will be aligned to 512 bytes.
** Files within chunks will follow a 64 byte alignment.
* Large files will be split into multiple chunks.
** Chunk size will be variable.
** 4 MB seems like a reasonable default size limit.
* Will primarily assume read-only images.
** Read/Write could be done by optionally storing cell bitmaps.


 struct BtPak0_Header_s {
 EIGHTCC magic;		//"BT2PACK0"
 u32 dirChkId;		//Directory Chunk Id
 u32 nDirEnts;		//Number of directory entries.
 u64 ofsChkInfo;	//Offset of chunk info table.
 u32 nChunks;		//Number of chunks in image.
 u32 blkmChkId;		//Block map chunk id
 };

The directory will claim any chunks it uses to itself.


 struct BtPak0_ChunkInfo_s {
 u64 ofsChk;		//offset of chunk within image
 u32 szChk;			//size of chunk (logical)
 u32 cszChk;		//compressed size of chunk
 u32 nextChk;		//next chunk (multi-chunk files)
 byte cm;			//Compression Method
 byte cfl;			//Chunk Flags
 byte shOsz;		//Shift for offset+size
 byte shCell;		//Shift for cells
 byte pad[8];
 };

Feilds:
* cm: 0=Store, 8=Deflate, 9=Deflate64, 10=BTLZH
* cfl|1: Chunk contains multiple logical files.
* cfl|2: Chunk is an allocation bitmap.
* nextChk: For multi-chunk files, gives the next chunk in the file.
** For chunks with multiple files, may give the chunk holding the cell bitmap.


 struct BtPak0_DirEnt_s {
 byte name[40];		//name (excludes path, UTF-8)
 u64 oszFile;		//offset + size of file (within chunk)
 u32 chkId;			//chunk containing file data
 u32 deNext;		//next DirEnt in current directory
 byte deTy;			//DirEnt type
 byte deFl;			//DirEnt flags
 byte resv[6];		//
 };
 deTy: 0=unused, 1=normal file, 2=directory

For multi-file chunks the oszFile feild will be decoded as:
* size=oszFile>>chunk.shOsz;
* offset=(ofzFile&((1<<chunk.shOsz)-1))<<chunk.shCell;
* For other chunks, it gives the logical file size.

Names:
* Names that fit within 40 bytes will be encoded directly.
* Otherwise, the name field will start with 0xFF, 0xFF, 0xFF, 0x00
** Name+8=u64 oszName; Name+16=u32 chkIdName;

Note that a file contained within a multi-file chunk may not span between chunks.


Optional Cell Bitmaps:
* Will exist for image-scope blocks, each of which is 512 bits.
* May be stored for chunks containing multiple files.
* Each cell or block will have 2 bits:
** 0=Unused
** 1=Start of chunk or file
** 2=Data for chunk or file
** 3=Reserved
