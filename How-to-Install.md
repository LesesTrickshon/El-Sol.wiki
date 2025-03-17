# How to Install El-Sol
El Sol *will have* many version and some Installation processes will be different to others, so please find the correct verson below and follow the tutorial

## List of Versions:
- [Sol Alpha 0.1](#sol-alpha-01)

## Versions:
## Sol Alpha 0.1
1. Go into the [Releases Tab seen here](https://github.com/LesesTrickshon/El-Sol/releases/tag/v.0-alpha.0.1) and download the files below
1. Now you should chack that you have installed [Python 3.10](https://www.python.org/downloads/release/python-3100/)
2. Create a venv for El Sol:
```
py -3.10 -m el-sol
```
3. Open the venv
On Windows (Powershel):
```
cd el-sol
./Scripts/Activate
```
On Linux (Bash):
```
cd el-sol
source ./bin/activate
```
4. Install the liberarys:
```
pip install tensorflow
pip install cv2
pip install matplot
```
5. Copy the attached files into the Dir
6. Create the needed dirs
On Windows (Powershell):
```
[dir]::mkdir "Data" || [path]::setlink { ~ } Data
$![open('file.txt')] || open('rating.txt', 'w')
[dir]::mkdir "Train Images" || [dir]::mkdir " trains" Image
cd ..
```
On Linux:
```
mkdir Data && cd Data
touch rating.txt
mkdir "Train Images" && mkdir Image
cd ..
```

---
You can also use the installer for linux
