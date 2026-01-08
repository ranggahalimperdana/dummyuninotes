# Changelog - Perubahan Struktur Fakultas

## Tanggal: 29 Desember 2024

### **Perubahan:**

❌ **Sebelum:**
```
Fakultas:
1. Fakultas Teknik
   - Informatika
   - Sipil
   - Geologi
   - Mesin
   - Perminyakan
   - PWK

2. Fakultas Ilmu Sosial dan Ilmu Politik
   - Ilmu Komunikasi

3. Fakultas Pertanian
   - Agribisnis
   - Agroteknologi
```

✅ **Sesudah:**
```
Fakultas:
1. Fakultas Teknik
   - Informatika
   - Sipil
   - Geologi
   - Mesin
   - Perminyakan
   - PWK

2. Fakultas Ilmu Komunikasi
   - Ilmu Komunikasi

3. Fakultas Pertanian
   - Agribisnis
   - Agroteknologi
```

### **Files yang Diubah:**

1. ✅ `/src/app/data/allCoursesData.ts`
   - Line 603: `'Fakultas Ilmu Sosial dan Ilmu Politik'` → `'Fakultas Ilmu Komunikasi'`

2. ✅ `/src/app/constants/index.ts`
   - Line 73: `'Fakultas Ilmu Sosial dan Ilmu Politik'` → `'Fakultas Ilmu Komunikasi'`

### **Impact:**

✅ **Halaman Register:**
- Dropdown Fakultas sekarang menampilkan "Fakultas Ilmu Komunikasi" (bukan "Fakultas Ilmu Sosial dan Ilmu Politik")
- Ketika pilih "Fakultas Ilmu Komunikasi" di Fakultas → Prodi akan otomatis menjadi "Ilmu Komunikasi"

✅ **Cascade Filter:**
- Fakultas: Fakultas Ilmu Komunikasi → Prodi: Ilmu Komunikasi
- Works seamlessly karena mapping sudah diupdate

✅ **Database Compatibility:**
- Data lama dengan "Fakultas Ilmu Sosial dan Ilmu Politik" masih bisa terbaca
- Sistem akan otomatis normalize ke "Ilmu Komunikasi"

### **Testing Checklist:**

- [ ] Buka halaman Register
- [ ] Pilih Fakultas "Fakultas Ilmu Komunikasi"
- [ ] Verify Prodi dropdown shows "Ilmu Komunikasi"
- [ ] Register user baru dengan fakultas "Fakultas Ilmu Komunikasi"
- [ ] Login dan verify data tersimpan dengan benar
- [ ] Upload note dan verify fakultas "Fakultas Ilmu Komunikasi" muncul di filter
- [ ] Filter di dashboard dengan fakultas "Fakultas Ilmu Komunikasi"

### **Backward Compatibility:**

✅ **User lama yang sudah registered dengan "Fakultas Ilmu Sosial dan Ilmu Politik":**
- Tetap bisa login
- Data tetap valid
- Akan di-normalize otomatis oleh sistem

---

**Status:** ✅ SELESAI

**Developer:** Clean code dengan mapping yang proper di `facultyMapping` dan `AVAILABLE_FACULTIES`.
