Suricata merupakan software yang bisa digunakan untuk melakukan kegiatan Network IDS, IPS dan Network Security Monitoring engine. Suricata merupakan software Open Source yang dikembangkan oleh organisasi non-profit dari Open Information Security Foundation (OISF).

1. Siapkan berbagai aplikasi pendukung sebelum menginstalasi suricata. Ketikan pada ubuntu server

`apt-get update`

`sudo apt-get -y install libpcre3 libpcre3-dbg libpcre3-dev \`

`build-essential autoconf automake libtool libpcap-dev libnet1-dev \`

`libyaml-0-2 libyaml-dev zlib1g zlib1g-dev libcap-ng-dev libcap-ng0 \`

`make libmagic-dev`

2. Install Suricata

`apt-get install suricata –y`

3. Ketika proses selesai, untuk dapat melihat versi suricata masukan perintah berikut:

`sudo suricata --build-info`

4. Untuk mengecek suricata sudah terinstal/sudah aktif masukan perintah berikut:

`sudo systemctl status suricata`

5. Sekarang kita perlu membuat file dokumen teks kosong untuk bernama _local.rules _di dalam folder aturan suricata

`touch /etc/suricata/rules/local.rules`

6. Setelah itu buka file konfigurasi menggunakan nano untuk membuat beberapa perubahan di dalamnya.

`nano /etc/suricata/suricata.yaml`

7. Di sini kami telah menetapkan HOME_NET 139.180.219.0

![suricata.yaml](https://user-images.githubusercontent.com/32896392/73118925-6a06f180-3f8d-11ea-9866-9a2105a26c52.png)

8. Sekarang buka file local.rules untuk menambahkan aturan penyaringan jaringan.

`nano /etc/suricata/rules/local.rules`

9. Kemudian masukan script dibawah ini kemudian simpan

`alert icmp any any -> 192.168.1.111 any (msg: “ICMP detected”; sid:10000001;) `

![local.rules](https://user-images.githubusercontent.com/32896392/73118987-32e51000-3f8e-11ea-9089-27997ee4e7e6.png)

10. Sekarang jalankan perintah berikut untuk membuat GRO (Generic receive offload) dinonaktifkan pada interface tertentu dengan bantuan Ethtool.

`ethtool -K ens3 gro off`

11. Masukan preintah dibawah ini untuk menghidupkan NIDS mode di suricata

`suricata -c /etc/suricata/suricata.yaml -i ens3`

![suricata.yaml ens 3](https://user-images.githubusercontent.com/32896392/73119020-bb63b080-3f8e-11ea-8e99-93ae2d7414ee.png)

12. Sekarang coba lakukan pemindaian Nmap terhadap server Suricata menggunakan OS Kali Linux dengan perintah berikut:

`nmap -sS -v -n -A 139.180.219.239 -T4`

![cyber attack using nmap](https://user-images.githubusercontent.com/32896392/73119063-5492c700-3f8f-11ea-91cb-c1e2dcd8231d.png)

13. Setelah proses nmap selesai di server Suricata, periksa log dengan perintah berikut:

`tail -f /var/log/suricata/fast.log`

![fast.log](https://user-images.githubusercontent.com/32896392/73119088-9facda00-3f8f-11ea-8ca4-382a7d606f34.png)


Referensi :

[Suricata User Guide](https://suricata.readthedocs.io/en/suricata-5.0.1/index.html)

[How to install suricata ids on ubuntu server](https://medium.com/@Alibaba_Cloud/how-to-install-suricata-ids-on-ubuntu-16-04-b6dcca70472c)

[Configure suricata ids ubuntu](https://www.hackingarticles.in/configure-suricata-ids-ubuntu/)

[Instalasi suricata](https://lms.onnocenter.or.id/wiki/index.php/Instalasi_Suricata)
