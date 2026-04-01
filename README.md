# Lab Report - W4 Bigdata Hadoop Hands-on
---
Ni'mah Fauziyyah A - 5027241103 - Bigdata (A) 2026
---
## Hadoop config & setup
- Membuat file bernama `docker-compose.yml`
```
services:
  namenode:
    image: apache/hadoop:3
    platform: linux/amd64
    hostname: namenode
    container_name: hadoop-namenode
    ports:
      - "9870:9870"   # NameNode Web UI
      - "8020:8020"   # NameNode RPC
    environment:
      ENSURE_NAMENODE_DIR: /tmp/hadoop-hadoop/dfs/name
    env_file:
      - ./hadoop.env
    command: ["hdfs", "namenode"]

  datanode:
    image: apache/hadoop:3
    platform: linux/amd64
    hostname: datanode
    container_name: hadoop-datanode
    depends_on:
      namenode:
        condition: service_started
    env_file:
      - ./hadoop.env
    command: ["hdfs", "datanode"]

  resourcemanager:
    image: apache/hadoop:3
    platform: linux/amd64
    hostname: resourcemanager
    container_name: hadoop-resourcemanager
    depends_on:
      datanode:
        condition: service_started
    ports:
      - "8088:8088"   # ResourceManager Web UI
    env_file:
      - ./hadoop.env
    command: ["yarn", "resourcemanager"]

  nodemanager:
    image: apache/hadoop:3
    platform: linux/amd64
    hostname: nodemanager
    container_name: hadoop-nodemanager
    depends_on:
      resourcemanager:
        condition: service_started
    ports:
      - "8042:8042"   # NodeManager Web UI
    env_file:
      - ./hadoop.env
    command: ["yarn", "nodemanager"]
```

- Membuat file bernama `hadoop.env`
```
CORE-SITE.XML_fs.defaultFS=hdfs://namenode:8020
CORE-SITE.XML_fs.default.name=hdfs://namenode:8020

HDFS-SITE.XML_dfs.namenode.rpc-address=namenode:8020
HDFS-SITE.XML_dfs.replication=1

MAPRED-SITE.XML_mapreduce.framework.name=yarn
MAPRED-SITE.XML_mapreduce.application.classpath=/opt/hadoop/share/hadoop/mapreduce/*:/opt/hadoop/share/hadoop/mapreduce/lib/*

YARN-SITE.XML_yarn.resourcemanager.hostname=resourcemanager
YARN-SITE.XML_yarn.nodemanager.pmem-check-enabled=false
YARN-SITE.XML_yarn.nodemanager.vmem-check-enabled=false
YARN-SITE.XML_yarn.nodemanager.aux-services=mapreduce_shuffle
YARN-SITE.XML_yarn.nodemanager.resource.memory-mb=2048
YARN-SITE.XML_yarn.scheduler.minimum-allocation-mb=512
YARN-SITE.XML_yarn.scheduler.maximum-allocation-mb=2048
```

- Jalankan `docker-compose up -d` untuk memulai Hadoop cluster dan memverifikasi dengan `docker ps` untuk melihat containers yg berjalan
![setup](assets/01setup.png)

- Masuk ke Container NameNode
Verifikasi HDFS aktif
![hdfs](assets/03hdfsaktif.png)

- Dashboard access :
1. NameNode Web UI: http://localhost:9870
2. ResourceManager Web UI: http://localhost:8088
3. NodeManager Web UI: http://localhost:8042
![dashboard](assets/02dashboard.png)

---
## 🔧 Lab 1 : HDFS CLI Operations
### Task 1.1: Membuat Direktori di HDFS
A. membuat direktori untuk data
```
hdfs dfs -mkdir -p /user/mahasiswa/kelompok1
```
B. Membuat struktur direktori proyek
```
hdfs dfs -mkdir -p /user/mahasiswa/kelompok1/input
hdfs dfs -mkdir -p /user/mahasiswa/kelompok1/output
```
#### Verifikasi
hdfs dfs -ls /user/mahasiswa/kelompok1
![task1.1](assets/04direktorihdfs.png)

Output dari perintah -ls adalah isi dari direktori /kelompok1

### Task 1.2: Upload File ke HDFS
A. Membuat file contoh di lokal
```
echo "Big Data Hadoop Hands-on" > sample-file.txt
echo -e "Ni'mah Fauziyyah Atok - 5027241103" >> sample-file.txt 
```

B. Upload ke HDFS
```
hdfs dfs -put sample-file.txt /user/mahasiswa/kelompok1/input/
```
#### Verifikasi file ter-upload
hdfs dfs -ls /user/mahasiswa/kelompok1/input/
![task1.2](assets/05uploadfilehdfs.png)

### Task 1.3: Membaca File dari HDFS
A. Menampilkan isi file
```
hdfs dfs -cat /user/mahasiswa/kelompok1/input/sample-file.txt
```

B. Menampilkan beberapa baris pertama
```
hdfs dfs -head /user/mahasiswa/kelompok1/input/sample-file.txt
```

C. Download file dari HDFS ke lokal
```
hdfs dfs -get /user/mahasiswa/kelompok1/input/sample-file.txt downloaded.txt
cat downloaded.txt
```
![task1.3](assets/06bacafile.png)

### Task 1.4: Cek Info File & Storage
A. Cek ukuran file
```
hdfs dfs -du -h /user/mahasiswa/kelompok1/input/
```

B Cek status sistem HDFS
```
hdfs dfsadmin -report
```

C. Cek replication factor file
```
hdfs dfs -stat "%r" /user/mahasiswa/kelompok1/input/sample-file.txt
```
![task1.4](assets/07infofile.png)

### Task 1.5: Operasi Lanjutan
A. Copy file di HDFS
```
hdfs dfs -cp /user/mahasiswa/kelompok1/input/sample-file.txt /user/mahasiswa/kelompok1/input/sample_copy.txt
```
B. Rename/Move file
```
hdfs dfs -mv /user/mahasiswa/kelompok1/input/sample_copy.txt /user/mahasiswa/kelompok1/input/backup.txt
```
C. Menghapus file
```
hdfs dfs -rm /user/mahasiswa/kelompok1/input/backup.txt
```
D. Cek replication factor (harusnya 1 karena setting cluster kita)
```
hdfs dfs -stat "%r" /user/mahasiswa/kelompok1/input/sample-file.txt
```
#### Verifikasi
![task1.5](assets/08oplanjut.png)

### Pertanyaan
#### 1. Berapa replication factor file sample-file.txt?
Replication factor untuk file sample-file.txt adalah 1, sesuai dengan konfigurasi pada hadoop.env (HDFS-SITE.XML_dfs.replication=1). Artinya, file tersebut hanya disimpan dalam satu salinan di dalam cluster.

![q1](assets/09q1.png)

#### 2. Berapa total ruang disk yang digunakan HDFS?
Total kapasitas ruang disk HDFS adalah 223.6 GB, dengan 44 KB yang sudah terpakai.

![q2](assets/10q2.png)

#### 3. Berapa jumlah DataNode yang aktif?
Jumlah DataNode yang aktif (Live Nodes) adalah 1, yaitu datanode:9866.

![q3](assets/11q3.png)

#### 4. Mengapa replication factor di cluster kita adalah 1, bukan 3 seperti default? Apa implikasinya terhadap fault tolerance?
Replication factor pada cluster ini diset menjadi 1 karena konfigurasi Hadoop yang digunakan hanya melibatkan satu DataNode, sehingga tidak memungkinkan adanya beberapa salinan data seperti pada konfigurasi default (3).

Implikasinya, tingkat fault tolerance menjadi sangat rendah, karena setiap file hanya memiliki satu copy. Jika DataNode tersebut mengalami gangguan atau down, maka data berisiko hilang sepenuhnya. Berbeda dengan replication factor 3 yang menyediakan beberapa salinan sehingga data tetap aman meskipun salah satu node gagal.

---
## 🔧 Lab 2: Explore Hadoop Web UI
### Tujuan
Memahami cara memonitor cluster Hadoop melalui web interface.

### Task 2.1: NameNode Web UI
http://localhost:9870

#### A. Overview
A. Versi Hadoop yang digunakan: 3.3.6
![O1](assets/12overview1.png)
B. Jumlah DataNode yang aktif (Live Nodes): 1
![O2](assets/13overview2.png)
C. Total kapasitas HDFS dan yang sudah terpakai: 44 KB (0%)
![O3](assets/14overview3.png)

#### B. Datanodes
A. Node: datanode:9866
B. Status: In service (Live)
C. Kapasitas: 223.63 GB
![datanodes](assets/15datanodes.png)

#### C. Detail Info
File: /user/mahasiswa/kelompok1/input/sample-file.txt
![browse](assets/16browse.png)
![fileInfo](assets/17fileinfo.png)

### Task 2.2: YARN ResourceManager Web UI
http://localhost:8088

#### A. Cluster Metrics
- Jumlah NodeManager aktif: 1
- Total Memory: 2 GB
- Total vCores: 8
![cluster](assets/18cluster.png)

#### B. Scheduler
- Jenis Scheduler: Capacity Scheduler
- Jumlah Queue: 1 (default)
![scheduler](assets/19scheduler.png)

---
## 🔧 Lab 3: Jalankan MapReduce WordCount
### Task 3.1: Download Dataset dari Internet
A. Download file shakespeare
```
curl -L -o shakespeare.txt https://www.gutenberg.org/cache/epub/100/pg100.txt
```
B. Cek ukuran file dan jumlah baris
```
ls -lh shakespeare.txt
wc -l shakespeare.txt
```
C. Lihat beberapa baris awal file
```
head -20 shakespeare.txt
```
![shakespeare](assets/20shakespeare.png)

### Task 3.2: Upload Dataset ke HDFS
A. Upload file shakespeare.txt ke HDFS
```
hdfs dfs -put shakespeare.txt /user/mahasiswa/kelompok1/input/
```

B. Verifikasi file telah terupload
```
hdfs dfs -ls -h /user/mahasiswa/kelompok1/input/
```
![verifikasi32](assets/21verifikasi32.png) 

C. Cek berapa block yang terbentuk dari file shakespeare.txt
```
hdfs fsck /user/mahasiswa/kelompok1/input/shakespeare.txt -blocks
```
![Cek Block](assets/22cekBlock.png)

### Task 3.3: Jalankan WordCount MapReduce Job

A. Pastikan output directory belum ada
hdfs dfs -rm -r /user/mahasiswa/kelompok1/output/wordcount 2>/dev/null

B. Jalankan WordCount (bawaan Hadoop)
```
hadoop jar ~/share/hadoop/mapreduce/hadoop-mapreduce-examples-*.jar \
wordcount \
/user/mahasiswa/kelompok1/input/shakespeare.txt \
/user/mahasiswa/kelompok1/output/wordcount
```
![WordCount](assets/23task331.png)
![WordCount](assets/24task332.png)

### Task 3.4: Monitor Job di YARN Web UI
http://localhost:8088

- Application ID: application_1775043647180_0003
- Status: SUCCEEDED (RUNNING → FINISHED)
- Elapsed Time: 27sec
- Jumlah Map Tasks: 1
- Jumlah Reduce Tasks: 1

![monitorJob](assets/25monitorjob1.png)
![monitorJob](assets/26monitorjob2.png)

### Task 3.5: Hasil Output
A. List output files
```
hdfs dfs -ls /user/mahasiswa/kelompok1/output/wordcount/
```
![task3.5](assets/27output.png)

B. Tampilkan 30 baris pertama hasil word count
```
hdfs dfs -cat /user/mahasiswa/kelompok1/output/wordcount/part-r-00000 | head -30
```
![task3.5](assets/28-30baris.png)

C. Cari kata-kata yang paling sering muncul
```
hdfs dfs -cat /user/mahasiswa/kelompok1/output/wordcount/part-r-00000 | sort -t$'\t' -k2 -nr | head -20
```
![task3.5](assets/29-muncul.png)

D. Download hasil ke lokal
```
hdfs dfs -get /user/mahasiswa/kelompok1/output/wordcount/part-r-00000 wordcount_result.txt
```
![task3.5](assets/30-download.png)

### Task 3.6: Tantangan Bonus — Bandingkan File Kecil vs. Besar
A. Menjalankan WordCount pada SEMUA file di folder input (sample.txt + shakespeare.txt)
```
hadoop jar ~/share/hadoop/mapreduce/hadoop-mapreduce-examples-*.jar \
wordcount \
-D mapreduce.map.memory.mb=256 \
-D mapreduce.reduce.memory.mb=256 \
/user/mahasiswa/kelompok1/input/ \
/user/mahasiswa/kelompok1/output/wordcount_all
```
![task3.6](assets/31-task361.png)
![task3.6](assets/32-task362.png)

B. Membandingkan hasilnya
```
hdfs dfs -cat /user/mahasiswa/kelompok1/output/wordcount_all/part-r-00000 | sort -t$'\t' -k2 -nr | head -20
```
![task3.6](assets/33-task363.png)

#### Pertanyaan
##### 1. Berapa block yang terbentuk dari file shakespeare.txt? Mengapa hanya sejumlah itu? (Hint: bandingkan ukuran file dengan block size 128 MB)
Jumlah block yang terbentuk dari file **shakespeare.txt** adalah **1 block**. Hal ini karena ukuran file tersebut (sekitar 5.1 MB) masih jauh lebih kecil dibandingkan dengan ukuran block default Hadoop yaitu **128 MB**, sehingga seluruh isi file cukup disimpan dalam satu block tanpa perlu dibagi lagi.

![qq1](assets/34q1.png)
##### 2. Sebutkan 5 kata yang paling sering muncul beserta frekuensinya!
```
5 Kata yg sering muncul beserta frekuensinya adalah:
the     25689
I       20717
and     19850
of      17111
to      17075
```
![qq1](assets/35q2.png)
##### 3. Berapa jumlah Map tasks yang dijalankan? Mengapa sejumlah itu?
Berdasarkan tampilan pada YARN Web UI, jumlah Map task yang dijalankan adalah 1. Hal ini disebabkan karena file input shakespeare.txt hanya terdiri dari satu block, sehingga seluruh data cukup diproses oleh satu Map task saja.

##### 4. Berapa jumlah Reduce tasks? Mengapa?
Jumlah Reduce task yang digunakan adalah 1, mengikuti konfigurasi default Hadoop yaitu mapreduce.job.reduces = 1.
![qq1](assets/36q4.png)
##### 5. Sebutkan file output yang dihasilkan di direktori output. Apa fungsi file _SUCCESS?
Terdapat dua file yang dihasilkan pada direktori output, yaitu:
- part-r-00000: berisi hasil akhir dari proses Reduce, berupa daftar kata beserta jumlah kemunculannya.
- _SUCCESS: file ini berfungsi sebagai penanda bahwa proses MapReduce telah selesai dengan berhasil. Keberadaan file ini menunjukkan job berjalan tanpa error, sedangkan jika tidak ada, kemungkinan job belum selesai atau mengalami kegagalan.

![qq1](assets/37q5.png)
##### 6. Berapa lama waktu yang dibutuhkan job untuk selesai (elapsed time)?
Durasi yang dibutuhkan hingga job selesai adalah sekitar 27 detik, sesuai informasi yang ditampilkan pada YARN Web UI.

#### Pertanyaan Bonus
##### 1. Apa perbedaan jumlah Map tasks jika input berupa satu file vs. satu direktori?
Jumlah Map task ditentukan oleh jumlah block dari data input. Jika input berupa satu file dengan satu block, maka hanya akan ada satu Map task. Namun, jika input berupa direktori yang berisi beberapa file, jumlah Map task dapat bertambah mengikuti total block dari seluruh file tersebut. Pada kasus ini, meskipun menggunakan direktori, jumlah Map task tetap 1 karena hanya terdapat satu file dengan satu block.

##### 2. Apakah kata-kata yang paling sering muncul berubah? Mengapa?
Kata-kata dengan frekuensi tertinggi tetap tidak berubah karena masih didominasi oleh isi file shakespeare.txt. Walaupun terdapat tambahan file lain seperti sample-file.txt, kontribusinya relatif kecil sehingga tidak memengaruhi daftar kata yang paling sering muncul.

## Lesson Learned Hands-On HADOOP
Melalui praktikum ini, saya memahami konsep dasar penggunaan Hadoop, mulai dari pengelolaan file di HDFS melalui CLI hingga menjalankan proses MapReduce. Saya juga mempelajari bagaimana data dibagi ke dalam block serta bagaimana Hadoop mendistribusikan proses komputasi melalui Map dan Reduce task. Selain itu, Web UI memberikan gambaran kondisi cluster secara langsung, seperti status node dan penggunaan resource. Selama proses, tidak ditemukan kendala yang signifikan karena sudah terbiasa dengan penggunaan CLI, meskipun sempat mengalami sedikit kendala performa saat alokasi memori terlalu besar.


