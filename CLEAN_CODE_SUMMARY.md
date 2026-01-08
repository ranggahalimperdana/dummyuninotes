# ✨ Clean Code Summary - UniNotes

Dokumen ini merangkum struktur clean code, best practices, dan dokumentasi yang sudah diterapkan di project UniNotes.

## 📋 Table of Contents
1. [Project Structure](#project-structure)
2. [Coding Standards](#coding-standards)
3. [Component Documentation](#component-documentation)
4. [Supabase Integration Points](#supabase-integration-points)
5. [Developer Guidelines](#developer-guidelines)

---

## 📁 Project Structure

```
uninotes/
├── src/
│   ├── app/
│   │   ├── components/
│   │   │   ├── Login.tsx                 # Auth: Login & Register
│   │   │   ├── Dashboard.tsx             # Main: Home & Browse Notes
│   │   │   ├── UploadNotes.tsx           # Upload: Create & Manage Notes
│   │   │   ├── CourseList.tsx            # Browse: Course Catalog
│   │   │   ├── CourseDetail.tsx          # Detail: Course Notes View
│   │   │   ├── ManageUsers.tsx           # Admin: User Management
│   │   │   └── UserProfile.tsx           # Profile: User Settings
│   │   ├── services/
│   │   │   ├── authService.ts            # 🔄 Auth logic
│   │   │   ├── noteService.ts            # 🔄 Note CRUD operations
│   │   │   ├── courseService.ts          # 🔄 Course data
│   │   │   └── userService.ts            # 🔄 User management
│   │   └── App.tsx                       # Root component
│   ├── styles/
│   │   ├── theme.css                     # Typography & theme tokens
│   │   └── fonts.css                     # Font imports
│   └── index.tsx                         # Entry point
├── docs/
│   ├── ARCHITECTURE.md                   # System architecture
│   ├── COMPONENT_GUIDE.md                # Component documentation
│   └── SERVICE_LAYER.md                  # Service pattern guide
├── SUPABASE_INTEGRATION_GUIDE.md         # 🔄 Supabase migration guide
├── CLEAN_CODE_SUMMARY.md                 # This file
└── README.md                             # Project overview

🔄 = Supabase Integration Point
```

---

## 🎯 Coding Standards

### 1. **TypeScript Interfaces**

✅ **GOOD:**
```typescript
/**
 * User interface
 * Represents a registered user in the system
 */
interface User {
  id: string;
  email: string;
  fullName: string;
  prodi: string;
  role: 'user' | 'admin';
  createdAt: string;
}
```

❌ **BAD:**
```typescript
// No documentation, unclear types
interface User {
  id: any;
  email: any;
  name: string;
  prodi: string;
}
```

### 2. **Function Documentation**

✅ **GOOD:**
```typescript
/**
 * Handle user login
 * 
 * @param email - User email address
 * @param password - User password
 * @returns User object if successful
 * @throws Error if credentials are invalid
 * 
 * 🔄 SUPABASE TODO:
 * - Replace localStorage with Supabase Auth
 */
const handleLogin = async (email: string, password: string): Promise<User> => {
  // Implementation
};
```

❌ **BAD:**
```typescript
const handleLogin = (email, password) => {
  // No documentation, no types
};
```

### 3. **Component Structure**

✅ **GOOD:**
```typescript
export default function ComponentName() {
  // =====================================================
  // STATE MANAGEMENT
  // =====================================================
  const [state1, setState1] = useState<Type>(initialValue);
  
  // =====================================================
  // 🔄 SUPABASE INTEGRATION POINT
  // Description of what needs to be integrated
  // =====================================================
  useEffect(() => {
    // Load data
  }, [dependencies]);
  
  // =====================================================
  // EVENT HANDLERS
  // =====================================================
  const handleEvent = () => {
    // Handle event
  };
  
  // =====================================================
  // RENDER
  // =====================================================
  return (
    <div>
      {/* Component JSX */}
    </div>
  );
}
```

### 4. **Supabase Integration Markers**

Semua bagian code yang perlu dimigrasi ke Supabase **HARUS** memiliki marker:

```typescript
// 🔄 SUPABASE INTEGRATION POINT #[NUMBER]
// [Description]
// 🔄 SUPABASE TODO:
// - [Specific action 1]
// - [Specific action 2]
```

**Example:**
```typescript
// 🔄 SUPABASE INTEGRATION POINT #1
// Load all notes from database
// 🔄 SUPABASE TODO:
// - Replace localStorage with: await supabase.from('notes').select('*')
// - Add loading state
// - Add error handling
// - Implement real-time subscriptions
```

---

## 📚 Component Documentation

### 🔐 **Login.tsx**
- **Purpose:** Authentication (login & register)
- **State:** `showRegister`, `formData`, `errors`
- **Integration Points:**
  - `handleLogin()` - User authentication
  - `handleRegister()` - User registration
- **Supabase Markers:** 2 integration points

### 🏠 **Dashboard.tsx**
- **Purpose:** Main dashboard with note browsing
- **State:** `allNotes`, `filteredNotes`, `selectedProdi`, `previewNote`
- **Features:**
  - Filter by prodi (9 programs)
  - Preview notes (IMG/PDF)
  - Download notes
  - Real-time note updates
- **Integration Points:**
  - Load all notes
  - Filter by prodi
  - Download file
  - Preview file
- **Supabase Markers:** 3 integration points

### 📤 **UploadNotes.tsx**
- **Purpose:** Upload and manage user's notes
- **State:** `userNotes`, `formData`, `selectedFile`, `editingNote`
- **Features:**
  - Upload PDF/IMG files
  - Edit note metadata
  - Delete notes
  - Preview own notes
  - Filter by course
- **Integration Points:**
  - Upload file to storage
  - Save note metadata
  - Update note
  - Delete note
  - Load user notes
- **Supabase Markers:** 5 integration points

### 📖 **CourseDetail.tsx**
- **Purpose:** Display notes for specific course
- **State:** `notes`, `likedNotes`, `showNotification`
- **Features:**
  - Course information header
  - List of course notes
  - Preview notes
  - Download notes
  - Like notes (deprecated)
- **Integration Points:**
  - Load notes by course code
  - Download file
  - Like/unlike (optional)
- **Supabase Markers:** 3 integration points

### 📚 **CourseList.tsx**
- **Purpose:** Browse all available courses
- **State:** `courses`, `filteredCourses`, `selectedFaculty`, `searchQuery`
- **Features:**
  - Search courses
  - Filter by faculty
  - Filter by prodi
  - Navigate to course detail
- **Integration Points:**
  - Load all courses
  - Filter courses
- **Supabase Markers:** 1 integration point

### 👥 **ManageUsers.tsx**
- **Purpose:** Admin panel for user management
- **State:** `users`, `searchQuery`, `selectedRole`
- **Features:**
  - View all users
  - Promote to admin
  - Delete users
  - Search users
  - Filter by role
- **Integration Points:**
  - Load all users
  - Update user role
  - Delete user
- **Supabase Markers:** 3 integration points

### 👤 **UserProfile.tsx**
- **Purpose:** User profile and settings
- **State:** `formData`, `isEditing`, `showNotification`
- **Features:**
  - View profile info
  - Edit profile
  - Change password
  - Logout
- **Integration Points:**
  - Load user profile
  - Update profile
  - Change password
- **Supabase Markers:** 2 integration points

---

## 🔄 Supabase Integration Points Summary

### **Total Integration Points: 19**

#### **By Component:**
| Component | Integration Points | Priority |
|-----------|-------------------|----------|
| Login.tsx | 2 | 🔴 High |
| Dashboard.tsx | 3 | 🔴 High |
| UploadNotes.tsx | 5 | 🔴 High |
| CourseDetail.tsx | 3 | 🟡 Medium |
| CourseList.tsx | 1 | 🟡 Medium |
| ManageUsers.tsx | 3 | 🟢 Low |
| UserProfile.tsx | 2 | 🟢 Low |

#### **By Category:**
| Category | Count | Components |
|----------|-------|------------|
| Authentication | 2 | Login |
| Note Management | 8 | Dashboard, UploadNotes, CourseDetail |
| File Operations | 4 | Dashboard, UploadNotes, CourseDetail |
| User Management | 3 | ManageUsers, UserProfile |
| Course Data | 2 | CourseList, CourseDetail |

---

## 👨‍💻 Developer Guidelines

### **1. Code Style**

#### **Naming Conventions:**
- **Components:** PascalCase (`Dashboard.tsx`)
- **Functions:** camelCase (`handleLogin()`)
- **Constants:** UPPER_SNAKE_CASE (`MAX_FILE_SIZE`)
- **Interfaces:** PascalCase (`UserProfile`)
- **CSS Classes:** kebab-case (Tailwind utilities)

#### **File Organization:**
```typescript
// 1. Imports
import { useState } from 'react';
import { Component } from './components/Component';

// 2. Interfaces/Types
interface Props { }

// 3. Component
export default function Component() {
  // 3a. State
  const [state, setState] = useState();
  
  // 3b. Effects
  useEffect(() => {}, []);
  
  // 3c. Handlers
  const handleClick = () => {};
  
  // 3d. Render
  return <div></div>;
}

// 4. Sub-components (if needed)
function SubComponent() {}
```

### **2. State Management**

#### **Local State (useState):**
- Component-specific data
- Form data
- UI state (modals, dropdowns)

#### **Global State (Props drilling):**
- User authentication status
- Current user data
- Theme/settings

#### **Server State (Supabase):**
- Notes data
- User profiles
- Course catalog

### **3. Error Handling**

```typescript
try {
  // 🔄 SUPABASE: API call
  const { data, error } = await supabase.from('notes').select('*');
  
  if (error) throw error;
  
  setData(data);
  showNotification('Success!', 'success');
  
} catch (error) {
  console.error('Error:', error);
  showNotification(
    error.message || 'An error occurred',
    'error'
  );
}
```

### **4. Loading States**

```typescript
const [isLoading, setIsLoading] = useState(false);

const fetchData = async () => {
  setIsLoading(true);
  
  try {
    // Fetch data
  } catch (error) {
    // Handle error
  } finally {
    setIsLoading(false);
  }
};

// In render:
{isLoading ? (
  <LoadingSpinner />
) : (
  <DataView data={data} />
)}
```

### **5. Event Handlers**

```typescript
// Prevent default & propagation
const handleSubmit = (e: React.FormEvent) => {
  e.preventDefault();
  e.stopPropagation();
  
  // Handle submission
};

// Async handlers
const handleDelete = async (id: string) => {
  if (!confirm('Are you sure?')) return;
  
  try {
    await deleteNote(id);
    showNotification('Deleted!', 'success');
  } catch (error) {
    showNotification('Failed to delete', 'error');
  }
};
```

### **6. Responsive Design**

**Mobile-First Approach:**
```tsx
<div className="
  px-4 py-2           {/* Mobile */}
  sm:px-6 sm:py-3     {/* Small screens (640px+) */}
  md:px-8 md:py-4     {/* Medium screens (768px+) */}
  lg:px-12 lg:py-6    {/* Large screens (1024px+) */}
  xl:px-16 xl:py-8    {/* XL screens (1280px+) */}
">
  Content
</div>
```

**Breakpoints:**
- `sm`: 640px (Tablets portrait)
- `md`: 768px (Tablets landscape)
- `lg`: 1024px (Small laptops)
- `xl`: 1280px (Desktops)
- `2xl`: 1536px (Large desktops)

### **7. Accessibility**

```tsx
{/* Semantic HTML */}
<button
  type="button"
  aria-label="Close modal"
  onClick={handleClose}
>
  <X className="w-4 h-4" />
  <span className="sr-only">Close</span>
</button>

{/* Form labels */}
<label htmlFor="email" className="...">
  Email
</label>
<input
  id="email"
  type="email"
  aria-required="true"
  aria-invalid={!!errors.email}
  aria-describedby="email-error"
/>
{errors.email && (
  <p id="email-error" role="alert">
    {errors.email}
  </p>
)}
```

---

## 📝 Documentation Standards

### **Component Header:**
```typescript
/**
 * ComponentName
 * 
 * Brief description of what this component does.
 * 
 * Features:
 * - Feature 1
 * - Feature 2
 * 
 * Integration Points:
 * - Supabase integration 1
 * - Supabase integration 2
 * 
 * @component
 */
```

### **Function Documentation:**
```typescript
/**
 * Brief description of function purpose
 * 
 * @param param1 - Description
 * @param param2 - Description
 * @returns Return value description
 * @throws Error conditions
 * 
 * 🔄 SUPABASE TODO:
 * - Migration step 1
 * - Migration step 2
 */
```

### **Interface Documentation:**
```typescript
/**
 * InterfaceName
 * Brief description
 */
interface InterfaceName {
  /** Field description */
  field1: string;
  
  /** Field description */
  field2?: number;
}
```

---

## ✅ Code Quality Checklist

### **Before Committing:**
- [ ] All functions have JSDoc comments
- [ ] All interfaces are documented
- [ ] Supabase integration points have `🔄` markers
- [ ] No console.log statements (use console.error for errors)
- [ ] No unused imports
- [ ] No unused variables
- [ ] TypeScript errors resolved
- [ ] Responsive design tested
- [ ] Accessibility checked
- [ ] Error handling implemented
- [ ] Loading states added

### **Before Supabase Migration:**
- [ ] All `🔄 SUPABASE` markers identified
- [ ] Database schema reviewed
- [ ] Storage buckets configured
- [ ] RLS policies understood
- [ ] Migration plan created
- [ ] Test data prepared
- [ ] Rollback plan ready

---

## 🎨 Design System

### **Color Palette (Neo-Brutalism):**
```css
/* Primary Colors (Google inspired) */
--color-blue: #4285F4;      /* Primary action */
--color-red: #EA4335;       /* Danger/PDF */
--color-yellow: #FBBC05;    /* Warning/Accent */
--color-green: #34A853;     /* Success/Confirm */

/* Neutrals */
--color-black: #000000;     /* Borders/Text */
--color-white: #FFFFFF;     /* Background */
--color-gray-50: #F9FAFB;
--color-gray-100: #F3F4F6;
--color-gray-600: #4B5563;
```

### **Typography:**
```css
/* Font Family */
font-family: 'Inter', monospace;

/* Sizes (default in theme.css) */
h1: text-4xl sm:text-6xl font-black
h2: text-3xl font-black
h3: text-xl font-black
body: text-base font-medium
small: text-sm font-bold
```

### **Shadows (Neo-Brutalism):**
```css
/* Default */
shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]

/* Hover */
shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]

/* Large */
shadow-[16px_16px_0px_0px_rgba(0,0,0,1)]
```

---

## 🚀 Performance Best Practices

### **1. Image Optimization:**
```typescript
// Use lazy loading
<img loading="lazy" src="..." alt="..." />

// Compress images before upload
// Max size: 10MB
// Recommended: < 2MB
```

### **2. Code Splitting:**
```typescript
// Lazy load components
const HeavyComponent = lazy(() => import('./HeavyComponent'));

// Wrap in Suspense
<Suspense fallback={<LoadingSpinner />}>
  <HeavyComponent />
</Suspense>
```

### **3. Memoization:**
```typescript
// Memoize expensive calculations
const expensiveValue = useMemo(() => {
  return computeExpensiveValue(data);
}, [data]);

// Memoize callbacks
const handleClick = useCallback(() => {
  doSomething(id);
}, [id]);
```

---

## 📞 Support & Resources

- **Documentation:** `/docs` folder
- **Supabase Guide:** `/SUPABASE_INTEGRATION_GUIDE.md`
- **Issues:** GitHub Issues
- **Questions:** Team Slack

---

**Last Updated:** December 2024  
**Maintained By:** Development Team  
**Status:** ✅ Active Development
