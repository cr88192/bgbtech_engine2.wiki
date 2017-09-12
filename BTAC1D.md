Basic Design:
* Relatively Cheap/Simple for hardware decode.
** Intended to allow for real-time incremental encode.
* Acceptable Quality/Bitrate
* Operates mostly by cramming 16 mono samples into 64-bit blocks.
* This format isn't really meant for general audio storage.

Stereo:
* May be achieved by interleaving left/right blocks.


64-bit blocks, 16 samples
* 47: 0, Samples (16x 3b)
* 53:48, Sample Step Size
* 63:54, Sample Predictor (Signed 10 bits).

Sample Step is encoded as a 4.2 minifloat.
*  0.. 7: (4, 5, 6, 7), (8, 10, 12, 14)
*  8..15: (16, 20, 24, 28), (32, 40, 48, 56)
* 16..23: (64, 80, 96, 112), (128, 160, 192, 224)
* 24..31: (256, 320, 384, 448), (512, 640, 768, 896)
* 32..39: (1024, 1280, 1536, 1792), (2048, 2560, 3072, 3584)
* 40..47: (4096, 5120, 6144, 7168), (8192, 10240, 12288, 14336)
* 48..55: (16384, 20480, 24576, 28672), (32768, 40960, 49152, 57344)
* 56..63: (65536, x, x, x), (x, x, x, x)

Sample Values are:
* 0, +(1*step/8)
* 1, +(3*step/8)
* 2, +(5*step/8)
* 3, +(7*step/8)
* 4, -(1*step/8)
* 5, -(3*step/8)
* 6, -(5*step/8)
* 7, -(7*step/8)

The encoder is responsible for making sure that the value does not overflow.
* The resulting predictor value in the case of overflow is undefined.
** It may either wrap, or produce a value in some extended range (which may or may not saturate).
** The decoder will not saturate the working predictor.
** An encoder is not allowed to rely on wraparound behavior.


Step Sizes 57-63 will be special cases.
* 63: 4/3 Absolute samples.
** Samples are encoded as an absolute value between -32768 and 32767.
** Even samples are 4 bit, odd samples are 3 bit.
** Low 48 bits are high 3 bits for each sample.
** High 8 bits are the lower bit for each sample.
* 62: 5-bit Center, 5-bit Range (R=65536, Mp/Np=2048, MaxSt=8192, MinSt=256)
* 61: 6-bit Center, 4-bit Range (R=16384, Mp/Np=1024, MaxSt=4096, MinSt=128)
* 60: 7-bit Center, 3-bit Range (R=4096, Mp/Np=512, MaxSt=2048, MinSt=64)

In modes 60..62, the sample range is unpacked, and each sample will interpolate between the minimum and maximum values.
* 0=Min
* 1=6/7 Min + 1/7 Max
* ...
* 6=1/7 Min + 6/7 Max
* 7=Max

Note that range may only cover part of the space, thus more precision is gained at the expense of a smaller range.
