# Documentasi (Supri)

Owner: fuadnur12
Tags: dynamic, jasper, table

- **Settingan Texfield**
    - **Jika Muncul null pd Textfield**
        
        ERROR : null biasanya muncul ketika textfield tersebut tidak ada nilainya (kosong)
        
        Solved : 
        1. Klik textfield yang memunculkan null
        2. Ceklis Blank When NULL
        
        ![image.png](Documentasi%20(Supri)/image.png)
        
    - **Textfield Dinamis**
        
        Ini digunakan untuk mengatasi masalah textfield yang isi datanya terpotong, 
        jadi textfield nantinya akan bergerak ke bawah sesuai panjang isi data
        
        langkah: 
        1. Klik textfield
        2. pilih StretchHeight
        
        ![image.png](Documentasi%20(Supri)/image%201.png)
        
    - **Textfield Teks Bold (style manual)**
        
        Teks Bold dapat berfungsi di EDOC harus disetting pada textfieldnya, yaitu dengan menambahkan style manual 
        
        ```
        "<style isBold='true' pdfFontName='Helvetica-Bold'>" + "Teks Bold / Field lain" + "</style>"
        ```
        
        langkah: 
        1. Klik textfield
        2. Masukkan kode yang diatas 
        3. pilih markup “style”
        
        ![image.png](Documentasi%20(Supri)/image%202.png)
        
    
- **Merubah Format Tgl**
    
    contoh: 
    format awal tgl : 2025-01-28 // **YYYY-MM-DD** (tahun-bulan-hari). 
    format indo tgl : 2025-01-28 // DD-MM-**YYYY** (hari-bulan-tahun). 
    
    **$F{tanggal_lahir}** != **null** ? **$F{tanggal_lahir}**.substring( 8, 10 )+"-"+**$F{tanggal_lahir}**.substring( 5, 7 )+"-"+**$F{tanggal_lahir}**.substring( 0, 4 ) : "" 
    
    ![tes.PNG](Documentasi%20(Supri)/tes.png)
    
- **Pengkondisian/Hide Komponen Jasper**
    
    ![image.png](Documentasi%20(Supri)/image%203.png)
    
    ```jsx
    $F{no_rm}.length() > 7 ? $F{no_rm}.charAt(7) : ""
    ```
    
    contoh hide satuan pada TD : 
    ($F{sistole} != null && !$F{sistole}.isEmpty() ? $F{sistole} : "") + ($F{diastole} != null && !$F{diastole}.isEmpty() ? " / " + $F{diastole} + " mmHg" : "")
    
    contoh hide satuan pada Suhu : 
    ($F{suhu} != null && !$F{suhu}.isEmpty() ? $F{suhu} + " °C" : "") 
    
    - **contoh hide komponen ini bisa digunakan untuk komponen apa saja seperti textfield, statictext, table, gmbr dll**
        1. sebagai contoh disini akan menghide statictext “no register” 
        2. kemudian pada print expression dimasukkan kode berikut : 
        $F{no_register}!=null &&!"".equals($F{no_register}) // ketika json no_register tidak ada isinya maka tidak ditampilkan 
        
        ![image.png](Documentasi%20(Supri)/image%204.png)
        
    - Hide pada page detail
        
        // hanya dipage 1
        new Boolean($V{PAGE_NUMBER}.intValue() != 1)
        
        // tidak muncul dipage 1
        new Boolean($V{PAGE_NUMBER}.intValue() == 1)
        
    - if else
        
        //munculin kelamin
        $F{identitas_kelamin}.contains("P")?"Perempuan":"" 
        atau bisa pakai equalsIgnoreCase (tanpa memperhatikan huruf besar/kecil).
        $F{identitas_kelamin}.equalsIgnoreCase("P")?"Perempuan":"" 
        
    
- **Replace Teks & Tag HTML Dalam Textfield**
    
    contoh replace tag html: 
    $F{nama_lengkap_1}.replace("\"","").replace("\\n","<br>").replace("<br>"," ").replace("</br>"," ").replace("<i>"," ").replace("</i>"," ").replace("<small>"," ").replace("</small>"," ")
    
    contoh replace Tgl NaN: 
    $F{tanggal_keluar_indo}.replace( "NaN undefined NaN", " " ).replace(" "," ")
    
- Buat Komponen Table
    1. Cari komponen table di menu palette sisi kanan kemudian drag table ke dalam page detail
        
        ![image.png](Documentasi%20(Supri)/image%205.png)
        
    2. Setelah di drag akan muncul jendela dataset. setting sesuai gamabr lalu klik finish
        
        ![image.png](Documentasi%20(Supri)/image%206.png)
        
    3. setalah itu akan muncul komponen table di band detail lalu klik 2x nanti akan muncul tab table seperti gambar.
    sisakan band detail saja, ini digunakan untuk menampilkan baris texfield nantinya
        1. untuk menambahkan kolom klik kanan pada object column
            
            ![image.png](Documentasi%20(Supri)/image%207.png)
            
        2. untuk mengedit lebar dan ketinggian kolom cari menu cell dibagian kanan pada menu propertie
            
            ![image.png](Documentasi%20(Supri)/image%208.png)
            
        3. bagian drag data json 
        1. klik menu dataset
        2. cari nama file json
        3. klik 2x terlebih dahulu nama objek array (diagnosis) sebelum drag data json ke bawah
        4, hasil drag data daru array (diagnosis)
            
            ![image.png](Documentasi%20(Supri)/image%209.png)
            
        4. input data json ke textfield seperti biasa
        **$V{REPORT_COUNT} (untuk nomor list )**
            
            ![image.png](Documentasi%20(Supri)/image%2010.png)
            
        5. setting Dataset ikuti langkah gambar
        1. klik table 
        2. klik dataset
        3. bagian 3  itu default dari langkah awal jika membuat table create new data set pada  point 2 diatas
        4. copy kode berikut  
            
            ```
            ((net.sf.jasperreports.engine.data.JsonDataSource)$P{REPORT_DATA_SOURCE}).subDataSource("diagnosis")
            ```
            
            5. pastikan nama sesuai dengan nama objek array yang akan ditampilkan (sesuai nama yg di klik 2x pada poin c bagian drag data json )
            
            ![image.png](Documentasi%20(Supri)/image%2011.png)
            
    4. klik preview akan tampil data array diagnosis 
        
        ![image.png](Documentasi%20(Supri)/image%2012.png)
        
- Frame Dinamis
    - Setingan Frame dasar
        
        Frame digunakan untuk membungkus elemen apa saja seperti textfied, statictext, table dll
        Tujuan : Agar layout tetap terstrukur, contohnya ketika ada elemen diatasnya bertambah atau berkurang secara dinamis maka frame bisa membantu agar elemen tetap rapi dan tidak berantakan.
        
        langkah :
        1. klik Frame yang diinginkan agar dinamis
        2. setting position type “floar” ( agar elemen frame mengambang, ketika ada pergerakan dari atas maka frame akan mengikuti pergerakan)
        
        ![image.png](Documentasi%20(Supri)/image%2013.png)
        
        ![image.png](Documentasi%20(Supri)/image%2014.png)
        
        Contoh frame SALAH tidak di type “float”
        
        ![image.png](Documentasi%20(Supri)/image%2015.png)
        
        Hasilnya texfield nama akan menabrak texfield tgl karena frame tidak disetting “float”
        
        ![image.png](Documentasi%20(Supri)/image%2016.png)
        
    - Setingan Frame didalam frame (border)
        
        Biasanya ini ketika ada template yang menggunakan bentuk kotak berdampingan yang mengharuskan kotak tersebut memiliki ukuran tinggi yang sama 
        
        1. pertama buat frame besar sebagai induk yg didalamnya nanti ada frame lain
        atur border sesuai kebutuhan 
            
            ![image.png](Documentasi%20(Supri)/image%2017.png)
            
        2. Tambhkan 2 frame atau lebih ke dalam frame induk yang telah dibuat diatas
        atur border sesuai kebutuhan 
        penting : stretch type  disetting “elementgroupheight”  (agar ukuran tinggi masing2 frame dapat mengikuti) 
            
            ![image.png](Documentasi%20(Supri)/image%2018.png)
            
            ![image.png](Documentasi%20(Supri)/image%2019.png)
            
        3. Contoh hasil
            
            ![image.png](Documentasi%20(Supri)/image%2020.png)
            
            ![image.png](Documentasi%20(Supri)/image%2021.png)