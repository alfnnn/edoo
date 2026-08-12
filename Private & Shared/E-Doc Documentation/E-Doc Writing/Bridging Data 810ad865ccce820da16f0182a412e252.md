# Bridging Data

Owner: fuadnur12
Tags: bridging, data pasien, edoc tulis

# **BRIDGING DATA EDOC TULIS**

---

## List Data Yang Bisa Di Bridging

```php
stdClass Object
(
    [id] => 884068
    [no_register] => 2501080147
    [id_pasien] => 294617
    [id_pasien_non_rm] => 
    [waktu_daftar] => 2025-01-08 00:01:00
    [waktu_keluar] => 2025-01-08 10:58:44
    [jenis] => Poliklinik
    [rawat] => Jalan
    [jenis_igd] => 
    [jenis_perawatan] => 
    [kondisi_keluar] => Hidup
    [menolak_dirawat] => 
    [id_instansi_perujuk] => 69
    [nakes_perujuk] => DAFTAR SETELAH KONTROL 
    [id_instansi_merujuk] => 
    [asal_pasien_rujuk] => 
    [diterima_kembali] => 
    [nama_pjwb] => 
    [telp_pjwb] => 
    [alamat_pjwb] => 
    [id_penjamin] => 1
    [nopolish] => 0001640797457
    [no_sep] => 0223R0390125V003331
    [no_rujukan] => 2025RI1735979622187
    [status] => Lama
    [biaya_daftar] => 0
    [biaya_kartu] => 0
    [nama_pjwb_finansial] => 
    [telp_pjwb_finansial] => 
    [alamat_pjwb_finansial] => 
    [doa] => 
    [dir] => 
    [id_users] => 900
    [langsung] => Tidak
    [lunas] => Sudah
    [onpayment] => 1
    [keterangan_tidak_bayar] => 
    [nilai_nominal] => 
    [keluar_rs] => 1
    [rujukan] => 66937
    [jenisreferensi] => 
    [jenisrequest] => 
    [polieksekutif] => 
    [jenis_lab] => 
    [keterangan] => 
    [pakai_resep] => Tidak
    [berkas] => Order
    [waktu_ready] => 
    [waktu_return] => 
    [waktu_konfirm_booking] => 2025-01-08 09:41:47
    [cara_masuk_eklaim] => 
    [adm_complete] => 1
    [rujukan_internal] => ya
    [tipe_bpjs] => non
    [false_emergency] => 
    [luka_luka] => 
    [nama] => EEM MAELAWATI     NY
    [kelamin] => P
    [alamat] => PERUM BUKIT TIARA BLOK Q4 NO 1 RT 040/008
    [telp] => 082246289906
    [agama] => Islam
    [no_identitas] => 3603184708770038
    [alergi] => disangkal 
    [rm_lama] => 
    [kelurahan] =>  Pasirjaya
    [kecamatan] => Cikupa
    [kabupaten] => Kab. Tangerang
    [provinsi] => BANTEN
    [pekerjaan] => Ibu Rumah Tangga (IRT)
    [penjamin] => BPJS Kesehatan
    [diskon] => 0
    [tanggal_lahir] => 1977-08-07
    [tempat_lahir] => LEBAK
    [waktu_lahir] => 
    [instansi_perujuk] => Klinik Ardhifa Medika
    [nama_ayah] => 
    [nama_ibu] => 
    [status_pernikahan] => Menikah
    [id_smf] => 
    [kasus_smf] => 
    [id_pendaftaran_old] => 
    [merged] => 
)
```

## Implementasi

Note : sisa mengganti key pasien

```php
<?= fill_doc($tipe, $pasien->nama) ?>
<?= fill_doc($tipe, $pasien->tanggal_lahir) ?>
<?= fill_doc($tipe, hitungUmurJustTahun($pasien->tanggal_lahir)) ?>
```

## Contoh Implementasi

```php
<table class="table-identitas">
    <tr>
        <td class="label-col">Nama Bayi</td>
        <td class="val-col">: <?= fill_doc($tipe, $pasien->nama) ?></td>
    </tr>
    <tr>
        <td class="label-col">No. Rekam Medis</td>
        <td class="val-col">: <?= fill_doc($tipe, $pasien->id_pasien) ?></td>
    </tr>
    <tr>
        <td class="label-col">Tanggal Lahir</td>
        <td class="val-col">: <?= fill_doc($tipe, indo_tgl($pasien->tanggal_lahir)) ?></td>
    </tr>
    <tr>
        <td class="label-col">Usia Gestasi</td>
        <td class="val-col">: <?= fill_doc($tipe, hitungUmurJustTahun($pasien->tanggal_lahir)) ?></td>
    </tr>
</table>
```

NOTE : terdapat beberapa function yang bisa di pakai pada file application>helpers>function_helper.php