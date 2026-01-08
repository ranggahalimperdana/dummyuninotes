# 🚀 Quick Reference Guide - UniNotes

Panduan cepat untuk developer yang bekerja dengan UniNotes.

## 📍 Navigation

### Main Files
```
/src/app/components/
├── Login.tsx           → Authentication
├── Dashboard.tsx       → Home page
├── UploadNotes.tsx     → Upload & manage notes
├── CourseList.tsx      → Browse courses
├── CourseDetail.tsx    → Course detail page
├── ManageUsers.tsx     → Admin panel
└── UserProfile.tsx     → User settings
```

### Documentation
```
/
├── README.md                        → Project overview
├── SUPABASE_INTEGRATION_GUIDE.md    → 🔄 Migration guide
├── CLEAN_CODE_SUMMARY.md            → Code standards
└── QUICK_REFERENCE.md               → This file

/docs/
├── ARCHITECTURE.md      → System design
├── COMPONENT_GUIDE.md   → Component docs
└── SERVICE_LAYER.md     → Service pattern
```

---

## 🔍 Finding Supabase Integration Points

### Search for Markers
```bash
# Search all Supabase markers
grep -r "🔄 SUPABASE" src/

# Search in specific component
grep "🔄 SUPABASE" src/app/components/Dashboard.tsx
```

### All Integration Points

| Component | Points | Lines | Priority |
|-----------|--------|-------|----------|
| **Login.tsx** | 2 | 50-100 | 🔴 High |
| **Dashboard.tsx** | 3 | 40-80 | 🔴 High |
| **UploadNotes.tsx** | 5 | 150-400 | 🔴 High |
| **CourseDetail.tsx** | 3 | 60-150 | 🟡 Medium |
| **CourseList.tsx** | 1 | 40-60 | 🟡 Medium |
| **ManageUsers.tsx** | 3 | 80-200 | 🟢 Low |
| **UserProfile.tsx** | 2 | 60-120 | 🟢 Low |

---

## 🛠️ Common Tasks

### 1. Add New Component

```typescript
/**
 * ComponentName
 * Description
 * @component
 */
import { useState } from 'react';

interface Props {
  // Props definition
}

export default function ComponentName({ }: Props) {
  // STATE
  const [state, setState] = useState();
  
  // EFFECTS
  // 🔄 SUPABASE INTEGRATION POINT
  // Description
  // 🔄 SUPABASE TODO:
  // - Task 1
  
  // HANDLERS
  const handleEvent = () => {};
  
  // RENDER
  return <div></div>;
}
```

### 2. Add Supabase Integration Point

```typescript
// =====================================================
// 🔄 SUPABASE INTEGRATION POINT #[NUMBER]
// [Clear description of what this does]
// =====================================================
/**
 * Function description
 * 
 * 🔄 SUPABASE TODO:
 * - Replace localStorage with: await supabase.from('table').select()
 * - Add loading state
 * - Add error handling
 * - Implement real-time updates (if needed)
 */
const functionName = async () => {
  // Current localStorage implementation
  const data = localStorage.getItem('key');
};
```

### 3. Add New Feature

```typescript
// 1. Add state
const [isLoading, setIsLoading] = useState(false);
const [error, setError] = useState<string | null>(null);
const [data, setData] = useState<Type[]>([]);

// 2. Add data fetching
useEffect(() => {
  const loadData = async () => {
    setIsLoading(true);
    setError(null);
    
    try {
      // 🔄 SUPABASE: Load data
      const saved = localStorage.getItem('key');
      if (saved) {
        setData(JSON.parse(saved));
      }
    } catch (err) {
      setError(err.message);
    } finally {
      setIsLoading(false);
    }
  };
  
  loadData();
}, []);

// 3. Add loading/error UI
{isLoading && <LoadingSpinner />}
{error && <ErrorMessage message={error} />}
{!isLoading && !error && <DataView data={data} />}
```

---

## 📦 Data Structures

### User
```typescript
interface User {
  id: string;
  email: string;
  fullName: string;
  prodi: string;
  role: 'user' | 'admin';
  createdAt: string;
}

// Storage Key: 'uninotes_users'
```

### Note
```typescript
interface Note {
  id: string;
  title: string;
  description: string;
  courseCode: string;
  courseName: string;
  prodi: string;
  fileType: 'PDF' | 'IMG';
  fileName: string;
  fileData: string; // Base64
  uploaderName: string;
  uploadDate: string;
}

// Storage Keys: 
// - 'uninotes_all_posts' (all public notes)
// - 'uninotes_user_uploads' (user's own notes)
```

### Course
```typescript
interface Course {
  code: string;      // e.g., "IF-101"
  title: string;     // e.g., "Algoritma Pemrograman"
  description: string;
  prodi: string;     // e.g., "Informatika"
  faculty: string;   // e.g., "FTIK"
  semester: number;
  credits: number;
  notes: number;     // Count of notes
}

// Storage Key: 'uninotes_courses'
```

---

## 🎨 Styling Quick Reference

### Colors
```tsx
{/* Primary Colors */}
bg-blue-500      text-blue-500      border-blue-500
bg-red-500       text-red-500       border-red-500
bg-yellow-500    text-yellow-500    border-yellow-500
bg-green-500     text-green-500     border-green-500

{/* Specific Hex Colors */}
bg-[#4285F4]  {/* Blue */}
bg-[#EA4335]  {/* Red */}
bg-[#FBBC05]  {/* Yellow */}
bg-[#34A853]  {/* Green */}
```

### Neo-Brutalism Shadows
```tsx
{/* Default */}
shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]

{/* Hover */}
hover:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]

{/* Large */}
shadow-[16px_16px_0px_0px_rgba(0,0,0,1)]
```

### Buttons
```tsx
{/* Primary Button */}
<button className="
  bg-blue-500 text-white 
  border-2 border-black 
  px-6 py-3 
  font-black uppercase 
  shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]
  hover:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]
  hover:-translate-y-1
  transition-all
  rounded-lg
">
  Button Text
</button>

{/* Danger Button */}
<button className="
  bg-red-500 text-white
  border-2 border-black
  px-4 py-2
  font-black
  shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]
  active:translate-x-[2px] active:translate-y-[2px]
  active:shadow-none
  rounded-lg
">
  Delete
</button>
```

### Cards
```tsx
<div className="
  bg-white 
  border-2 border-black 
  p-6 
  shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]
  hover:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]
  hover:-translate-y-1
  transition-all
  rounded-xl
">
  Card Content
</div>
```

### Responsive Grid
```tsx
<div className="
  grid 
  grid-cols-1           {/* Mobile: 1 column */}
  sm:grid-cols-2        {/* Tablet: 2 columns */}
  lg:grid-cols-3        {/* Desktop: 3 columns */}
  gap-4 sm:gap-6 lg:gap-8
">
  {items.map(item => <Card key={item.id} />)}
</div>
```

---

## 🔧 Common Functions

### Show Notification
```typescript
const [showNotification, setShowNotification] = useState(false);
const [notificationMessage, setNotificationMessage] = useState('');
const [notificationType, setNotificationType] = useState<'success' | 'error'>('success');

const showNotif = (message: string, type: 'success' | 'error' = 'success') => {
  setNotificationMessage(message);
  setNotificationType(type);
  setShowNotification(true);
  setTimeout(() => {
    setShowNotification(false);
  }, 3000);
};

// Usage:
showNotif('Operation successful!', 'success');
showNotif('Something went wrong', 'error');
```

### File Upload
```typescript
const [selectedFile, setSelectedFile] = useState<File | null>(null);

const handleFileChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  const file = e.target.files?.[0];
  
  if (!file) return;
  
  // Validate file type
  const allowedTypes = ['application/pdf', 'image/jpeg', 'image/png', 'image/jpg'];
  if (!allowedTypes.includes(file.type)) {
    showNotif('File type not supported', 'error');
    return;
  }
  
  // Validate file size (10MB)
  const maxSize = 10 * 1024 * 1024;
  if (file.size > maxSize) {
    showNotif('File too large (max 10MB)', 'error');
    return;
  }
  
  setSelectedFile(file);
};

// Convert to base64
const fileToBase64 = (file: File): Promise<string> => {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = () => resolve(reader.result as string);
    reader.onerror = reject;
    reader.readAsDataURL(file);
  });
};
```

### Download File
```typescript
const handleDownload = (fileData: string, fileName: string) => {
  const link = document.createElement('a');
  link.href = fileData;
  link.download = fileName;
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
};
```

### Filter Array
```typescript
// Filter notes by prodi
const filterNotes = (notes: Note[], prodi: string) => {
  if (prodi === 'Semua') return notes;
  return notes.filter(note => note.prodi === prodi);
};

// Search in array
const searchNotes = (notes: Note[], query: string) => {
  const lowerQuery = query.toLowerCase();
  return notes.filter(note =>
    note.title.toLowerCase().includes(lowerQuery) ||
    note.description.toLowerCase().includes(lowerQuery) ||
    note.courseName.toLowerCase().includes(lowerQuery)
  );
};
```

---

## 🗂️ localStorage Keys

```typescript
// Authentication
'uninotes_current_user'      // Current logged-in user
'uninotes_users'             // All registered users

// Notes
'uninotes_all_posts'         // All public notes
'uninotes_user_uploads'      // Current user's notes
'uninotes_liked_notes'       // Array of liked note IDs

// Courses
'uninotes_courses'           // All courses data

// Settings
'uninotes_theme'             // Theme preference (if added)
```

---

## 🎯 Role-Based Access

### User Role
```typescript
// Can:
- View all notes
- Upload notes
- Edit own notes
- Delete own notes
- Download notes
- Like notes
- View own profile

// Cannot:
- Manage users
- Delete other's notes
- Promote users to admin
```

### Admin Role
```typescript
// Can do everything User can, plus:
- Promote users to admin
- Delete any notes
- View all users
- Manage system settings
```

### Check Role
```typescript
const isAdmin = (user: User) => user.role === 'admin';

// In component:
{isAdmin(currentUser) && (
  <AdminPanel />
)}
```

---

## 🔍 Debugging Tips

### Check localStorage
```javascript
// In browser console:
localStorage.getItem('uninotes_current_user')
localStorage.getItem('uninotes_all_posts')
localStorage.getItem('uninotes_users')

// Clear all data:
localStorage.clear()

// Clear specific key:
localStorage.removeItem('uninotes_current_user')
```

### Common Issues

**1. "User not found"**
```typescript
// Check if users exist
const users = JSON.parse(localStorage.getItem('uninotes_users') || '[]');
console.log('Total users:', users.length);
```

**2. "Notes not loading"**
```typescript
// Check notes data
const notes = JSON.parse(localStorage.getItem('uninotes_all_posts') || '[]');
console.log('Total notes:', notes.length);
console.log('Sample note:', notes[0]);
```

**3. "File upload not working"**
```typescript
// Check file size and type
console.log('File:', selectedFile);
console.log('Size:', selectedFile?.size);
console.log('Type:', selectedFile?.type);
```

---

## 📊 Prodi & Faculty Mapping

### Fakultas FTIK (Teknik & Informatika)
- Informatika
- Teknik Sipil
- Teknik Geologi
- Teknik Perminyakan
- Teknik Mesin

### Fakultas FIKOM (Komunikasi)
- Ilmu Komunikasi

### Fakultas FP (Pertanian)
- Perencanaan Wilayah dan Kota (PWK)
- Agribisnis
- Agroteknologi

---

## 🚀 Quick Commands

### Development
```bash
# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Search Code
```bash
# Find all Supabase markers
grep -r "🔄 SUPABASE" src/

# Find TODO comments
grep -r "TODO" src/

# Find specific component usage
grep -r "Dashboard" src/
```

---

## 📞 Help & Support

### Documentation
- **Architecture:** `/docs/ARCHITECTURE.md`
- **Components:** `/docs/COMPONENT_GUIDE.md`
- **Services:** `/docs/SERVICE_LAYER.md`
- **Supabase:** `/SUPABASE_INTEGRATION_GUIDE.md`
- **Clean Code:** `/CLEAN_CODE_SUMMARY.md`

### External Resources
- [React Docs](https://react.dev)
- [TypeScript Docs](https://www.typescriptlang.org/docs/)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Supabase Docs](https://supabase.com/docs)
- [Lucide Icons](https://lucide.dev)

---

**Last Updated:** December 2024  
**Quick Access:** Keep this file open while coding!  
**Tip:** Use Cmd+F / Ctrl+F to quickly find what you need
