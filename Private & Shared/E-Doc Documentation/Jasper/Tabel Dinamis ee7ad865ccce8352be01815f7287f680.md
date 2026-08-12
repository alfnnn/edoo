# Tabel Dinamis

Owner: fuadnur12
Tags: dynamic, jasper, table

1. Elemen Table pada jasper membutuhkan dataset. Jika belum membuat dataset maka ikuti langkah-langkahnya di [Membuat Dataset Baru](Membuat%20Dataset%20Baru%20a70ad865ccce8332b20a8160330ce3dc.md) 
2. Pada tab Pallette pilih elemen “Table” kemudian drag & drop ke dalam band Details

![Screenshot from 2023-04-17 10-55-37.png](Tabel%20Dinamis/Screenshot_from_2023-04-17_10-55-37.png)

1. Akan muncul tampilan seperti ini. Pilih opsi “Create table using an existing dataset” kemudian pilih dataset yang tadi sudah dibuat. Selanjutnya pilih Next

![Untitled](Tabel%20Dinamis/Untitled.png)

1. Pada tampilan selanjutnya pilih opsi “Use a JRDatasource expression”

![Untitled](Tabel%20Dinamis/Untitled%201.png)

1. Kemudian ganti isi JRDatasource Expression nya dengan script ini (ganti data_anda_disini dengan path JSON data yang ingin ditampilkan):

```xml
((net.sf.jasperreports.engine.data.JsonDataSource)$P{REPORT_DATA_SOURCE}).subDataSource("data_anda_disini")
```

Hasilnya seperti ini :

![Screenshot from 2023-04-17 11-11-33.png](Tabel%20Dinamis/Screenshot_from_2023-04-17_11-11-33.png)

Kemudian klik Next

1. Selanjutnya pilih field yang ingin ditampilkan pada tabel. Proses nya kurang lebih sama dengan step 7 dan 8 di [Membuat Dataset Baru](Membuat%20Dataset%20Baru%20a70ad865ccce8332b20a8160330ce3dc.md). Kemudian klik Next

![Screenshot from 2023-04-17 11-12-34.png](Tabel%20Dinamis/Screenshot_from_2023-04-17_11-12-34.png)

1. Di tampilan selanjutnya kita bisa atur tampilan Table sesuai kebutuhan. Pada umumnya kita hanya menggunakan header tabel dan isi tabel, maka pada bagian bawah hilangkan tanda centang pada opsi selain “Add column header” seperti ini :

![Screenshot from 2023-04-17 11-20-18.png](Tabel%20Dinamis/Screenshot_from_2023-04-17_11-20-18.png)

1. Selanjutnya kita bisa hilangkan warna background pada Table Header. Klik bagian kotak warna Table Header

![Screenshot from 2023-04-17 11-36-32.png](Tabel%20Dinamis/Screenshot_from_2023-04-17_11-36-32.png)

1. Set slider Transparency ke nilai 0, kemudian klik OK

![Screenshot from 2023-04-17 11-39-36.png](Tabel%20Dinamis/Screenshot_from_2023-04-17_11-39-36.png)

1. Lakukan cara yang sama untuk Column Header, Detail, dan Alt. Row Detail

![Screenshot from 2023-04-17 11-43-00.png](Tabel%20Dinamis/Screenshot_from_2023-04-17_11-43-00.png)

1. Terakhir klik Finish, dan tabel berhasil dibuat

## Adjustments

Agar tampilan tabel sesuai dengan mayoritas dokumen pada E-Doc maka beberapa pengaturan perlu dibuat, seperti : 

- **Free Layout**
    
    Agar elemen di dalam cell bisa digerakkan dengan bebas dan tidak mengikuti bentuk cell. Caranya dengan klik kanan > Arrange in Container > Free Layout. Lakukan cara ini untuk semua cell pada tabel
    
- **Dynamic Element**
    
    Table pada dasarnya adalah elemen dinamis dimana bentuk cell nya akan mengikuti bentuk elemen yang ada di dalamnya, maka kita hanya perlu membuat Text Field di dalamnya menjadi dinamis dengan cara: 
    
    1. Klik pada Text Field > tab Properties > pilih opsi Text Field > Text Adjust di set ke “StretchHeight”
        
        ![Untitled](Tabel%20Dinamis/Untitled%202.png)
        
    2. pilih opsi Appearance > Position Type di set ke “Float”
    
    ![Untitled](Tabel%20Dinamis/Untitled%203.png)
    
    Lakukan cara tersebut untuk semua Text Field