# Nim 文件 I/O 示例

这个 demo 展示了如何使用 Nim 进行文件读写操作。

## 概念

Nim 提供了多种文件操作方式，包括同步和异步 I/O。

## main.nim

```nim
import std/[os, streams, strutils, sequtils]

# 准备测试文件路径
let
  testDir = "test_files"
  textFile = testDir / "sample.txt"
  linesFile = testDir / "lines.txt"
  dataFile = testDir / "data.bin"

# ===== 1. 创建测试目录 =====
echo "===== 1. 创建测试目录 ====="
createDir(testDir)
echo "目录已创建: ", testDir

# ===== 2. 写入文本文件 =====
echo "\n===== 2. 写入文本文件 ====="
let content = "Hello, Nim!\n这是第二行\n这是第三行\n中文内容测试"
writeFile(textFile, content)
echo "已写入文本文件: ", textFile

# ===== 3. 读取文本文件 =====
echo "\n===== 3. 读取文本文件 ====="
let readContent = readFile(textFile)
echo "文件内容:"
echo readContent

# ===== 4. 写入多行文本 =====
echo "\n===== 4. 写入多行文本 ====="
var lines: seq[string] = @[]
for i in 1..10:
  lines.add("第 " & $i & " 行")
writeFile(linesFile, lines.join("\n"))
echo "已写入 ", lines.len, " 行到: ", linesFile

# ===== 5. 逐行读取 =====
echo "\n===== 5. 逐行读取 ====="
let file = open(linesFile)
while not file.endOfFile():
  let line = file.readLine()
  echo "  ", line
file.close()

# ===== 6. 使用 Streams 读取 =====
echo "\n===== 6. 使用 Streams 读取 ====="
let stream = newFileStream(textFile, fmRead)
if stream != nil:
  var lineNum = 1
  while not stream.atEnd():
    let line = stream.readLine()
    echo "  [$1] %2" % [$lineNum, line]
    inc lineNum
  stream.close()

# ===== 7. 检查文件信息 =====
echo "\n===== 7. 检查文件信息 ====="
echo "文件存在: ", fileExists(textFile)
echo "目录存在: ", dirExists(testDir)
echo "文件大小: ", getFileSize(textFile), " 字节"
echo "文件修改时间: ", getLastModificationTime(textFile)

# ===== 8. 复制和移动文件 =====
echo "\n===== 8. 复制和移动文件 ====="
let copyFile = testDir / "sample_copy.txt"
copyFile(textFile, copyFile)
echo "已复制到: ", copyFile

let movedFile = testDir / "sample_moved.txt"
moveFile(copyFile, movedFile)
echo "已移动到: ", movedFile

# ===== 9. 遍历目录 =====
echo "\n===== 9. 遍历目录 ====="
echo "目录内容:"
for kind, path in walkDir(testDir):
  let name = path.splitPath.tail
  let typeStr = case kind
    of pcFile: "文件"
    of pcDir: "目录"
    of pcLink: "链接"
    else: "其他"
  echo "  [$1] %2" % [typeStr, name]

# ===== 10. 删除文件 =====
echo "\n===== 10. 清理测试文件 ====="
removeFile(textFile)
removeFile(linesFile)
removeFile(movedFile)
removeDir(testDir)
echo "测试文件已清理"
```
