# Autogrow Textarea

Owner: fuadnur12
Tags: autogrow, fix format, textarea

## Preview

---

![image.png](Autogrow%20Textarea/image.png)

## HTML File

### script

`<script type="text/javascript">`

`function init_doc(doc_id, data, operation){`

…

`var app = new Vue({`

`…`

} `mounted : {`

`this.init();`  

```jsx
// Initial auto-grow for pre-filled textareas
  this.$nextTick(() => {
      document.querySelectorAll("textarea").forEach(autoGrow);
  });

  // ini contoh ketika ada textarea dalam modal
  // $('#TabelKolaborasiModal').on('shown.bs.modal', () => {
  //    autocomplete(configNakes2(data));
  //    $('#TabelKolaborasiModal').find('textarea').forEach(autoGrow);
  });

```

}

`})`

}

### Global Function

```jsx
// Global autogrow mechanism for textareas
  function autoGrow(element) {
      // Set base height (setara dengan +/- 3 baris) agar tidak terlalu menciut
      element.style.height = "75px"; 
      // Sesuaikan tinggi dengan scrollHeight
      element.style.height = (element.scrollHeight + 2) + "px";
  }

  document.addEventListener("input", function(e) {
      if (e.target.tagName.toLowerCase() === "textarea") {
          autoGrow(e.target);
      }
  });
```

`</script>`

# Contoh Implementasi

1. Pada tag textarea
    
    Note : jangan lupa di tag textarea di styling min-height
    
    ```jsx
    <textarea 
    		class="form-control" 
    		id="tindakan_keperawatan_data"
    		v-model="temporary.tabel_kolaborasi.tindakan" 
    		style="min-height: 150px;">
    </textarea>
    ```
    

1. Pada method/function saveModal
contoh : save modal diagnosa
    
    ```jsx
    saveDiagKeperawatan: function () {
          this.diagnosa_keperawatan_freetext = ""
          let no = 1;
    
          this.index_expand_diagnosa_keperawatan.forEach((v, i) => {
              v.forEach((x, j) => {
                  if (x.selected) {
                      // const diagnosaKeperawatan = this.external_link.diagnosa_keperawatan_list[i].data[j];
                      // this.diagnosa_keperawatan_freetext += `${no}. ${diagnosaKeperawatan.diagnosa} \n`;
                      const diagnosaKeperawatan = this.external_link.diagnosa_keperawatan_list[i].data[j];
                      const diagnosaText = diagnosaKeperawatan.diagnosa.replace('|', '-').trim();
                      this.diagnosa_keperawatan_freetext += `${no}. ${diagnosaText}\n`;
                      no++;
                  }
              })
          })
    
    			// autogrow textarea (sesuaikan id nya)
          this.$nextTick(() => {
              const evalArea = document.getElementById("diagnosa_keperawatan");
              if (evalArea) autoGrow(evalArea);
          });
    
          $('#hasilDiagKeperawatanModal').modal('toggle');
      },
    ```
    
2. Pada Bridging
contoh : save modal diagnosa
    
    ```jsx
    function bridgingListDiagnosis3(data) {
          if (data.external_link.diagnosa_list.length === 1) {
              let hasilDiagnosa = "";
              data.external_link.diagnosa_list[0].layanan.forEach((v, i) => {
                  hasilDiagnosa += `${i + 1}. ${v.icd_x} - ${v.nama_sebab_sakit} ${v.deskripsi ? "- " + v.deskripsi : ""}\n`;
              });
    
              data.diagnosa_freetext_3 = hasilDiagnosa;
    
              setTimeout(() => {
                  const evalArea = document.getElementById("diagnosis-text-3");
                  if (evalArea) autoGrow(evalArea);
              }, 100);
          }
      }
    ```
    

## Update Issue

-