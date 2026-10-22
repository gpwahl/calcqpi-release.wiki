# Description
Data from calcQPI are saved in a format called IDL format. This is a data format that is suitable for 3D arrays. The IDL files are used to store the result from CQPI calculations using [[Continuum LDOS calculations using calcqpi|calcQPI]].

# Details of the format
The IDL files consist of a short text header of 12 lines followed by the binary data. An example for a file is, e.g.,
<pre>
 
Mon Apr 12 23:45:38 2021
320
320
40
2
2
-1
-1
-0.4
0.4
0
[binary data from here]
</pre>
Explanation of each line:
| Header | Description |
|---|---|
| | Comment (here empty) |
| Mon Apr 12 23:45:38 2021 | date |
| 320 | pixels in x direction (xpixels) |
| 320 | pixels in y direction (ypixels) |
| 40 | layers |
| 2 | lateral physical size in x |
| 2 | lateral physical size in y |
| -1 | offset in x |
| -1 | offset in y |
| -0.4 | energy, low end |
| 0.4 | energy, high end |
| 0 | setpoint current |

Then follows the data as binary data as an array of floats (4 bytes per number) in one block.

=Code to read IDL files in various programming languages=
==Reading .idl files in C++==
The code used in C++ to read the binary data is as follows:
<pre>
for(k=0;k<layers;k++)
  for(j=0;j<ypixels;j++)
    for(i=0;i<xpixels;i++) {
      float dummy;
      file.read(char*(&dummy),sizeof(float));
      data[i][j][k]=(double)dummy;
}
</pre>

==Reading .idl files in Matlab==
Code for reading these in Matlab:
<pre>
function [realdata ftdata] = idlimport(fname);
%IDLIMPORT imports the .idl file as a 3D matrix

fid=fopen(fname);
headerlines=cell(12,1);
for i=1:12
    headerlines{i,1}=fgetl(fid);
end
data=fread(fid,'single');
fclose(fid);

realdata=reshape(data,[str2num(headerlines{3}),str2num(headerlines{4}),str2num(headerlines{5})]);

ftdata=zeros(size(realdata,1),size(realdata,2),size(realdata,3));
for j=1:size(realdata,3)
    ftdata(:,:,j)=fftshift(fft2(realdata(:,:,j)-mean(realdata(:,:,j),'all')));
    ftdata(:,:,j)=abs(ftdata(:,:,j));
end

sprintf('%.f x %.f pixels, %.f layers, max energy %.2f eV ',size(realdata,1),size(realdata,2),size(realdata,3),str2num(headerlines{11}))

end
</pre>


==Reading .idl files in Python==
Code for reading these in Python:
<pre>
def Read_idl(idl_file):
    Header = []
    with open(idl_file,mode="rb") as fid:
        for i in range(12):#first 12 lines are header information
            Header.append(fid.readline())
        data= np.fromfile(fid,dtype=np.single) #rest of the binary info goes here

    nx = int(Header[2]) #LDOS pixels x
    ny = int(Header[3]) #LDOS pixels y
    layers = int(Header[4]) #number of energy layers

    data= data.reshape((layers,nx,ny)) #LDOS
    return data,Header
</pre>
