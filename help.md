# 1. 先停掉旧服务（端口 4567 或 intelligent_medical 相关 java 进程）
Get-CimInstance Win32_Process -Filter "Name='java.exe'" |
  Where-Object { $_.CommandLine -match 'intelligent_medical' } |
  ForEach-Object { Stop-Process -Id $_.ProcessId -Force }

# 2. 再打包（JAR 不能被占用）
cd "G:\需要加密的文件\intelligent_medical-master"
mvn clean package -DskipTests

# 3. 只启动一个实例
java -jar target\intelligent_medical-1.0-SNAPSHOT.jar


# 4. 测试地址
http://127.0.0.1:4567/engine/diagnosis?symptom=头痛,发热&sex=男&age=30&size=5
