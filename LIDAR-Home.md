LIDAR wiki!
Each packet is organized as follows:								
<start byte> <index> <speed> <Data 0> <Data 1> <Data 2> <Data 3> <checksum>								
where:								
start byte is 0xFA								
index is the index byte in the 90 packets, going from A0 (packet 0, readings 0 to 3) to F9 (packet 89, readings 356 to 359).								
Start from A0 (packet 0, readings 0 to 3) to F9 (packet 89, readings 356 to 359).								
speed is a two-byte information, little-endian. It represents the speed, in 64th of RPM (aka value in RPM represented in fixed point, with 6 bits used for the decimal part).								
Data 0:3 Each one is 4 bytes long, and organized as follows:								
byte 0 : <distance 7:0>								
Distance information is in mm, and coded on 13 or 14 bits.								
The maximum distance is around 6m.								
   byte 1 : <"invalid data" flag> <"strength warning" flag>        <distance 13:8>								
bit 6 of byte 1 is a warning when the reported strength is greatly inferior to what is expected at this distance.								
This may happen when the material has a low reflectance (black material...), or when the dot does not have the expected size or shape (porous material, transparent fabric, grid, edge of an object...), or maybe when there are parasitic reflections (glass... ).								
The bit 7 of byte 1 indicates that the distance could not be calculated.								
When bit is set, the second byte is always 80, and the values of the first byte seem to be only 02, 03, 21, 25, 35 or 50...								
When it's 21, then the whole block is 21 80 XX XX, but for all the other values it's the data block is YY 80 00 00 maybe it's a code to say what type of error ? 								
35 is preponderant, 21 seems to be when the beam is interrupted by the supports of the cover) .								
   byte 2 : <signal strength 7:0>								
   byte 3 : <signal strength 15:8>								
Byte 2 and 3 are the LSB and MSB of the strength indication. This value can get very high when facing a retroreflector.								
checksum is a two-byte checksum of the packet.								
The algorithm is as follows, provided that data is the list of the 20 first bytes, in the same order they arrived in.								
								
def checksum(data):								
        # group the data by word, little endian								
        data_list = []								
        for t in range(10):								
            data_list.append( data[2*t] + (data[2*t+1] &lt;&lt; 8) )								
        # compute the checksum.								
        chk32 = 0								
        for data in data_list:								
            chk32 = (chk32 &lt;&lt; 1) + data								
								
        # return a value wrapped around on 15bits, and truncated to still fit into 15 bits								
        checksum = (chk32 &amp; 0x7FFF) + ( chk32 &gt;&gt; 15 ) # wrap around to fit into 15 bits								
        checksum = checksum &amp; 0x7FFF # truncate to 15 bits								
        return int( checksum )								
								
