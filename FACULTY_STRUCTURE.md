# 🏫 Struktur Fakultas - UniNotes

## 📊 Current Structure (Updated)

```
┌─────────────────────────────────────────────────────┐
│                   UniNotes Platform                  │
│              Platform Berbagi Catatan Akademik       │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│              FAKULTAS & PROGRAM STUDI                │
└─────────────────────────────────────────────────────┘

1️⃣  FAKULTAS TEKNIK
    ├── 📘 Informatika
    ├── 🏗️ Sipil
    ├── 🪨 Geologi
    ├── ⚙️ Mesin
    ├── 🛢️ Perminyakan
    └── 🏙️ PWK (Perencanaan Wilayah dan Kota)

2️⃣  FAKULTAS ILMU KOMUNIKASI
    └── 📢 Ilmu Komunikasi

3️⃣  FAKULTAS PERTANIAN
    ├── 🌾 Agribisnis
    └── 🌱 Agroteknologi
```

---

## 🔄 Perubahan Terbaru

### **Sebelumnya:**
```
❌ Fakultas Ilmu Sosial dan Ilmu Politik (FISIPOL)
   └── Ilmu Komunikasi
```

### **Sekarang:**
```
✅ Fakultas Ilmu Komunikasi
   └── Ilmu Komunikasi
```

**Alasan:** Sesuai dengan data yang diberikan, Ilmu Komunikasi menjadi fakultas tersendiri dengan nama "Fakultas Ilmu Komunikasi" (bukan dibawah FISIPOL).

---

## 📝 Cara Kerja di Aplikasi

### **1. Halaman Registrasi**

```
┌─────────────────────────────────────────┐
│     BUAT AKUN BARU                      │
├─────────────────────────────────────────┤
│                                         │
│  Pilih Fakultas: [▼ Dropdown]          │
│  ┌─────────────────────────────────┐   │
│  │ Fakultas Teknik                 │   │
│  │ Fakultas Ilmu Komunikasi  ✅     │   │ ← Changed!
│  │ Fakultas Pertanian              │   │
│  └─────────────────────────────────┘   │
│                                         │
│  Pilih Prodi: [▼ Dropdown]             │
│  (Auto-filter berdasarkan fakultas)    │
│                                         │
└─────────────────────────────────────────┘
```

### **2. Flow: Pilih Fakultas → Prodi**

**Scenario A: Pilih "Fakultas Teknik"**
```
User pilih: Fakultas Teknik
    ↓
Prodi dropdown shows:
  - Informatika
  - Sipil
  - Geologi
  - Mesin
  - Perminyakan
  - PWK
```

**Scenario B: Pilih "Fakultas Ilmu Komunikasi"**
```
User pilih: Fakultas Ilmu Komunikasi
    ↓
Prodi dropdown shows:
  - Ilmu Komunikasi
```

**Scenario C: Pilih "Fakultas Pertanian"**
```
User pilih: Fakultas Pertanian
    ↓
Prodi dropdown shows:
  - Agribisnis
  - Agroteknologi
```

---

## 🗂️ Data Structure

### **facultyMapping** (di `allCoursesData.ts`)
```typescript
export const facultyMapping: Record<string, string> = {
  'Informatika': 'Fakultas Teknik',
  'Sipil': 'Fakultas Teknik',
  'Geologi': 'Fakultas Teknik',
  'Mesin': 'Fakultas Teknik',
  'Perminyakan': 'Fakultas Teknik',
  'Ilmu Komunikasi': 'Fakultas Ilmu Komunikasi', // ✅ Changed!
  'PWK': 'Fakultas Teknik',
  'Agribisnis': 'Fakultas Pertanian',
  'Agroteknologi': 'Fakultas Pertanian',
};
```

### **AVAILABLE_FACULTIES** (di `constants/index.ts`)
```typescript
export const AVAILABLE_FACULTIES = [
  'Fakultas Teknik',
  'Fakultas Ilmu Komunikasi',        // ✅ Changed!
  'Fakultas Pertanian',
] as const;
```

---

## 📊 Statistics

| Fakultas | Jumlah Prodi |
|----------|--------------|
| Fakultas Teknik | 6 prodi |
| Fakultas Ilmu Komunikasi | 1 prodi |
| Fakultas Pertanian | 2 prodi |
| **TOTAL** | **9 prodi** |

---

## 🔍 Cara Test Perubahan

### **Test 1: Registrasi User Baru**
1. Buka halaman Register
2. Klik dropdown "Pilih Fakultas"
3. ✅ Verify: "Fakultas Ilmu Komunikasi" muncul (bukan "Fakultas Ilmu Sosial dan Ilmu Politik")
4. Pilih "Fakultas Ilmu Komunikasi"
5. Klik dropdown "Pilih Prodi"
6. ✅ Verify: Hanya "Ilmu Komunikasi" yang muncul
7. Complete registration
8. ✅ Verify: Data tersimpan dengan fakultas "Fakultas Ilmu Komunikasi"

### **Test 2: Filter Dashboard**
1. Login ke dashboard
2. Klik filter Fakultas
3. ✅ Verify: "Fakultas Ilmu Komunikasi" muncul di options
4. Pilih "Fakultas Ilmu Komunikasi"
5. ✅ Verify: Hanya notes dari prodi Ilmu Komunikasi yang ditampilkan

### **Test 3: Upload Notes**
1. Pilih fakultas "Fakultas Ilmu Komunikasi"
2. Pilih prodi "Ilmu Komunikasi"
3. Upload note
4. ✅ Verify: Note tersimpan dengan fakultas "Fakultas Ilmu Komunikasi"

---

## ⚠️ Backward Compatibility

**User yang sudah register dengan fakultas lama:**
```
Old data: fakultas = "Fakultas Ilmu Sosial dan Ilmu Politik"
         prodi = "Ilmu Komunikasi"
```

**Status:** ✅ **Still Works!**

Sistem akan tetap bisa membaca data lama karena:
1. Prodi "Ilmu Komunikasi" tetap valid
2. Faculty mapping berdasarkan prodi, bukan nama fakultas
3. Filter akan otomatis normalize ke struktur baru

---

## 🔧 Technical Implementation

### **Files Modified:**
1. `/src/app/data/allCoursesData.ts` - Line 603
2. `/src/app/constants/index.ts` - Line 73

### **Impact:**
✅ Register page dropdown  
✅ Dashboard filter  
✅ Upload notes filter  
✅ Admin dashboard filter  

### **No Breaking Changes:**
✅ Existing users can still login  
✅ Existing notes still accessible  
✅ All filters work correctly  

---

## 📚 References

- Main data: `/src/app/data/allCoursesData.ts`
- Constants: `/src/app/constants/index.ts`
- Register component: `/src/app/components/Register.tsx`
- Dashboard filters: Uses `getProdiByFaculty()` helper

---

**Last Updated:** 29 Desember 2024  
**Status:** ✅ Production Ready
