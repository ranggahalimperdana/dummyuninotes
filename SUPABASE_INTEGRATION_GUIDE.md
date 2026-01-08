# 🔄 Panduan Integrasi Supabase - UniNotes

Dokumen ini menjelaskan semua integration points antara UniNotes dengan Supabase untuk migrasi dari localStorage ke database real-time.

## 📋 Daftar Isi
1. [Database Schema](#database-schema)
2. [Storage Buckets](#storage-buckets)
3. [Authentication](#authentication)
4. [Integration Points](#integration-points)
5. [Migration Checklist](#migration-checklist)

---

## 🗄️ Database Schema

### Table: `users`
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email TEXT UNIQUE NOT NULL,
  full_name TEXT NOT NULL,
  prodi TEXT NOT NULL,
  role TEXT DEFAULT 'user' CHECK (role IN ('user', 'admin')),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable Row Level Security
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

-- Policies
CREATE POLICY "Users can read all users" ON users FOR SELECT USING (true);
CREATE POLICY "Users can update own profile" ON users FOR UPDATE USING (auth.uid() = id);
CREATE POLICY "Admins can update any user" ON users FOR UPDATE USING (
  EXISTS (SELECT 1 FROM users WHERE id = auth.uid() AND role = 'admin')
);
```

### Table: `courses`
```sql
CREATE TABLE courses (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  code TEXT UNIQUE NOT NULL,
  title TEXT NOT NULL,
  description TEXT,
  prodi TEXT NOT NULL,
  faculty TEXT NOT NULL,
  semester INTEGER,
  credits INTEGER,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable Row Level Security
ALTER TABLE courses ENABLE ROW LEVEL SECURITY;

-- Policies
CREATE POLICY "Anyone can read courses" ON courses FOR SELECT USING (true);
CREATE POLICY "Admins can manage courses" ON courses FOR ALL USING (
  EXISTS (SELECT 1 FROM users WHERE id = auth.uid() AND role = 'admin')
);
```

### Table: `notes`
```sql
CREATE TABLE notes (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  title TEXT NOT NULL,
  description TEXT,
  course_code TEXT REFERENCES courses(code) ON DELETE CASCADE,
  file_type TEXT NOT NULL CHECK (file_type IN ('PDF', 'IMG')),
  file_path TEXT NOT NULL,
  file_name TEXT NOT NULL,
  file_size INTEGER,
  uploaded_by UUID REFERENCES users(id) ON DELETE SET NULL,
  uploader_name TEXT NOT NULL,
  download_count INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_notes_course_code ON notes(course_code);
CREATE INDEX idx_notes_uploaded_by ON notes(uploaded_by);
CREATE INDEX idx_notes_created_at ON notes(created_at DESC);

-- Enable Row Level Security
ALTER TABLE notes ENABLE ROW LEVEL SECURITY;

-- Policies
CREATE POLICY "Anyone can read notes" ON notes FOR SELECT USING (true);
CREATE POLICY "Authenticated users can create notes" ON notes FOR INSERT 
  WITH CHECK (auth.uid() = uploaded_by);
CREATE POLICY "Users can update own notes" ON notes FOR UPDATE 
  USING (auth.uid() = uploaded_by);
CREATE POLICY "Users can delete own notes" ON notes FOR DELETE 
  USING (auth.uid() = uploaded_by);
CREATE POLICY "Admins can manage all notes" ON notes FOR ALL USING (
  EXISTS (SELECT 1 FROM users WHERE id = auth.uid() AND role = 'admin')
);
```

### Table: `user_note_likes` (Optional - jika fitur like tetap digunakan)
```sql
CREATE TABLE user_note_likes (
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  note_id UUID REFERENCES notes(id) ON DELETE CASCADE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  PRIMARY KEY (user_id, note_id)
);

-- Enable Row Level Security
ALTER TABLE user_note_likes ENABLE ROW LEVEL SECURITY;

-- Policies
CREATE POLICY "Users can manage own likes" ON user_note_likes FOR ALL 
  USING (auth.uid() = user_id);
CREATE POLICY "Anyone can read likes" ON user_note_likes FOR SELECT USING (true);
```

---

## 📦 Storage Buckets

### Bucket: `notes-files`
```javascript
// Create bucket di Supabase Dashboard atau via code:
const { data, error } = await supabase.storage.createBucket('notes-files', {
  public: true, // Set false jika ingin private
  fileSizeLimit: 10485760, // 10MB
  allowedMimeTypes: ['application/pdf', 'image/jpeg', 'image/png', 'image/jpg']
});
```

**Storage Policies:**
```sql
-- Allow authenticated users to upload
CREATE POLICY "Authenticated users can upload notes"
ON storage.objects FOR INSERT
TO authenticated
WITH CHECK (bucket_id = 'notes-files');

-- Allow users to update their own files
CREATE POLICY "Users can update own files"
ON storage.objects FOR UPDATE
TO authenticated
USING (auth.uid()::text = (storage.foldername(name))[1]);

-- Allow users to delete their own files
CREATE POLICY "Users can delete own files"
ON storage.objects FOR DELETE
TO authenticated
USING (auth.uid()::text = (storage.foldername(name))[1]);

-- Allow anyone to read files
CREATE POLICY "Anyone can read notes files"
ON storage.objects FOR SELECT
TO public
USING (bucket_id = 'notes-files');
```

---

## 🔐 Authentication

### Email/Password Authentication
```typescript
// Sign Up
const { data, error } = await supabase.auth.signUp({
  email: email,
  password: password,
  options: {
    data: {
      full_name: fullName,
      prodi: prodi
    }
  }
});

// Sign In
const { data, error } = await supabase.auth.signInWithPassword({
  email: email,
  password: password
});

// Sign Out
const { error } = await supabase.auth.signOut();

// Get Current User
const { data: { user } } = await supabase.auth.getUser();
```

---

## 🔄 Integration Points

### 1️⃣ **Authentication (Login.tsx)**

**File:** `/src/app/components/Login.tsx`

**Lokasi:** Lines 50-100 (handleLogin & handleRegister functions)

**Current Implementation:**
```typescript
// 🔄 SUPABASE: localStorage authentication
const users = JSON.parse(localStorage.getItem('uninotes_users') || '[]');
```

**Supabase Implementation:**
```typescript
// Login
const handleLogin = async (email: string, password: string) => {
  const { data, error } = await supabase.auth.signInWithPassword({
    email,
    password
  });
  
  if (error) {
    throw new Error(error.message);
  }
  
  // Fetch user profile
  const { data: profile } = await supabase
    .from('users')
    .select('*')
    .eq('id', data.user.id)
    .single();
    
  return profile;
};

// Register
const handleRegister = async (email: string, password: string, fullName: string, prodi: string) => {
  // 1. Create auth user
  const { data: authData, error: authError } = await supabase.auth.signUp({
    email,
    password,
    options: {
      data: { full_name: fullName, prodi }
    }
  });
  
  if (authError) throw new Error(authError.message);
  
  // 2. Create user profile
  const { data: profile, error: profileError } = await supabase
    .from('users')
    .insert({
      id: authData.user.id,
      email,
      full_name: fullName,
      prodi,
      role: 'user'
    })
    .select()
    .single();
    
  if (profileError) throw new Error(profileError.message);
  
  return profile;
};
```

---

### 2️⃣ **Dashboard - Load All Notes (Dashboard.tsx)**

**File:** `/src/app/components/Dashboard.tsx`

**Lokasi:** Lines 40-60 (useEffect for loading notes)

**Current Implementation:**
```typescript
// 🔄 SUPABASE: Load from localStorage
const savedNotes = localStorage.getItem('uninotes_all_posts');
```

**Supabase Implementation:**
```typescript
useEffect(() => {
  const loadNotes = async () => {
    setIsLoading(true);
    
    // Fetch all notes with course and uploader info
    const { data, error } = await supabase
      .from('notes')
      .select(`
        *,
        courses (
          code,
          title,
          prodi,
          faculty
        )
      `)
      .order('created_at', { ascending: false });
    
    if (error) {
      console.error('Error loading notes:', error);
      setIsLoading(false);
      return;
    }
    
    // Transform data
    const transformedNotes = data.map(note => ({
      id: note.id,
      title: note.title,
      description: note.description,
      courseCode: note.course_code,
      courseName: note.courses.title,
      prodi: note.courses.prodi,
      fileType: note.file_type,
      fileName: note.file_name,
      uploaderName: note.uploader_name,
      uploadDate: new Date(note.created_at).toLocaleDateString('id-ID'),
      downloadCount: note.download_count
    }));
    
    setAllNotes(transformedNotes);
    setFilteredNotes(transformedNotes);
    setIsLoading(false);
  };
  
  loadNotes();
  
  // Real-time subscription for new notes
  const subscription = supabase
    .channel('notes-changes')
    .on('postgres_changes', 
      { event: '*', schema: 'public', table: 'notes' },
      (payload) => {
        console.log('Notes changed:', payload);
        loadNotes(); // Reload notes on any change
      }
    )
    .subscribe();
  
  return () => {
    subscription.unsubscribe();
  };
}, []);
```

---

### 3️⃣ **Upload Notes (UploadNotes.tsx)**

**File:** `/src/app/components/UploadNotes.tsx`

**Lokasi:** Lines 150-250 (handleSubmit function)

**Current Implementation:**
```typescript
// 🔄 SUPABASE: Save to localStorage
localStorage.setItem('uninotes_user_uploads', JSON.stringify(updatedNotes));
```

**Supabase Implementation:**
```typescript
const handleSubmit = async (e: React.FormEvent) => {
  e.preventDefault();
  setIsUploading(true);
  
  try {
    // 1. Upload file to Supabase Storage
    const fileExt = selectedFile.name.split('.').pop();
    const fileName = `${Date.now()}-${selectedFile.name}`;
    const filePath = `${user.id}/${fileName}`;
    
    const { error: uploadError } = await supabase.storage
      .from('notes-files')
      .upload(filePath, selectedFile, {
        cacheControl: '3600',
        upsert: false
      });
    
    if (uploadError) throw uploadError;
    
    // 2. Get file type
    const fileType = selectedFile.type === 'application/pdf' ? 'PDF' : 'IMG';
    
    // 3. Insert note metadata to database
    const { data: note, error: dbError } = await supabase
      .from('notes')
      .insert({
        title: formData.title,
        description: formData.description,
        course_code: formData.courseCode,
        file_type: fileType,
        file_path: filePath,
        file_name: selectedFile.name,
        file_size: selectedFile.size,
        uploaded_by: user.id,
        uploader_name: user.full_name
      })
      .select()
      .single();
    
    if (dbError) throw dbError;
    
    // 4. Update UI
    showNotification('Catatan berhasil diupload!', 'success');
    resetForm();
    
  } catch (error) {
    console.error('Upload error:', error);
    showNotification('Gagal mengupload catatan', 'error');
  } finally {
    setIsUploading(false);
  }
};
```

---

### 4️⃣ **Download Notes (Dashboard.tsx, CourseDetail.tsx)**

**File:** Multiple components

**Lokasi:** handleDownload functions

**Current Implementation:**
```typescript
// 🔄 SUPABASE: Simulated download
showNotif(`Mengunduh "${note.title}"...`, 'success');
```

**Supabase Implementation:**
```typescript
const handleDownload = async (note: Note) => {
  try {
    // 1. Get signed URL from Supabase Storage
    const { data, error } = await supabase.storage
      .from('notes-files')
      .createSignedUrl(note.file_path, 60); // 60 seconds expiry
    
    if (error) throw error;
    
    // 2. Download file
    const link = document.createElement('a');
    link.href = data.signedUrl;
    link.download = note.file_name;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    
    // 3. Increment download count
    await supabase
      .from('notes')
      .update({ download_count: note.download_count + 1 })
      .eq('id', note.id);
    
    showNotif(`"${note.title}" berhasil diunduh!`, 'success');
    
  } catch (error) {
    console.error('Download error:', error);
    showNotif('Gagal mengunduh file', 'error');
  }
};
```

---

### 5️⃣ **Preview Notes (Dashboard.tsx, UploadNotes.tsx, CourseDetail.tsx)**

**File:** Multiple components

**Lokasi:** Preview modal sections

**Current Implementation:**
```typescript
// 🔄 SUPABASE: Using base64 fileData from localStorage
<img src={note.fileData} alt={note.title} />
```

**Supabase Implementation:**
```typescript
const handlePreview = async (note: Note) => {
  try {
    setIsLoadingPreview(true);
    
    // Get public URL for preview
    const { data } = supabase.storage
      .from('notes-files')
      .getPublicUrl(note.file_path);
    
    setPreviewUrl(data.publicUrl);
    setShowPreview(true);
    
  } catch (error) {
    console.error('Preview error:', error);
    showNotif('Gagal memuat preview', 'error');
  } finally {
    setIsLoadingPreview(false);
  }
};

// In modal:
{note.file_type === 'IMG' ? (
  <img
    src={previewUrl}
    alt={note.title}
    className="w-full h-auto max-h-[90vh] object-contain bg-gray-100"
  />
) : (
  <iframe
    src={previewUrl}
    className="w-full h-[90vh]"
    title={note.title}
  />
)}
```

---

### 6️⃣ **Delete Notes (UploadNotes.tsx)**

**File:** `/src/app/components/UploadNotes.tsx`

**Lokasi:** handleDelete function

**Current Implementation:**
```typescript
// 🔄 SUPABASE: Delete from localStorage
const updatedNotes = userNotes.filter(n => n.id !== id);
localStorage.setItem('uninotes_user_uploads', JSON.stringify(updatedNotes));
```

**Supabase Implementation:**
```typescript
const handleDelete = async (noteId: string, filePath: string) => {
  try {
    // 1. Delete file from storage
    const { error: storageError } = await supabase.storage
      .from('notes-files')
      .remove([filePath]);
    
    if (storageError) throw storageError;
    
    // 2. Delete note metadata from database
    const { error: dbError } = await supabase
      .from('notes')
      .delete()
      .eq('id', noteId);
    
    if (dbError) throw dbError;
    
    showNotification('Catatan berhasil dihapus', 'success');
    
  } catch (error) {
    console.error('Delete error:', error);
    showNotification('Gagal menghapus catatan', 'error');
  }
};
```

---

### 7️⃣ **Edit Notes (UploadNotes.tsx)**

**File:** `/src/app/components/UploadNotes.tsx`

**Lokasi:** handleUpdate function

**Current Implementation:**
```typescript
// 🔄 SUPABASE: Update in localStorage
const updatedNotes = userNotes.map(n => 
  n.id === editingNote.id ? { ...n, ...formData } : n
);
localStorage.setItem('uninotes_user_uploads', JSON.stringify(updatedNotes));
```

**Supabase Implementation:**
```typescript
const handleUpdate = async (noteId: string, updates: any) => {
  try {
    const { error } = await supabase
      .from('notes')
      .update({
        title: updates.title,
        description: updates.description,
        course_code: updates.courseCode,
        updated_at: new Date().toISOString()
      })
      .eq('id', noteId);
    
    if (error) throw error;
    
    showNotification('Catatan berhasil diperbarui', 'success');
    
  } catch (error) {
    console.error('Update error:', error);
    showNotification('Gagal memperbarui catatan', 'error');
  }
};
```

---

### 8️⃣ **User Management (ManageUsers.tsx)**

**File:** `/src/app/components/ManageUsers.tsx`

**Lokasi:** Multiple functions (promote, demote, delete)

**Current Implementation:**
```typescript
// 🔄 SUPABASE: localStorage user management
const users = JSON.parse(localStorage.getItem('uninotes_users') || '[]');
```

**Supabase Implementation:**
```typescript
// Promote user to admin
const handlePromoteToAdmin = async (userId: string) => {
  try {
    const { error } = await supabase
      .from('users')
      .update({ role: 'admin' })
      .eq('id', userId);
    
    if (error) throw error;
    
    showNotification('User berhasil dipromosikan', 'success');
    
  } catch (error) {
    console.error('Promote error:', error);
    showNotification('Gagal mempromosikan user', 'error');
  }
};

// Delete user
const handleDeleteUser = async (userId: string) => {
  try {
    // 1. Delete user's files from storage
    const { data: notes } = await supabase
      .from('notes')
      .select('file_path')
      .eq('uploaded_by', userId);
    
    if (notes && notes.length > 0) {
      const filePaths = notes.map(n => n.file_path);
      await supabase.storage
        .from('notes-files')
        .remove(filePaths);
    }
    
    // 2. Delete user (will cascade delete notes due to FK)
    const { error } = await supabase
      .from('users')
      .delete()
      .eq('id', userId);
    
    if (error) throw error;
    
    showNotification('User berhasil dihapus', 'success');
    
  } catch (error) {
    console.error('Delete user error:', error);
    showNotification('Gagal menghapus user', 'error');
  }
};
```

---

## ✅ Migration Checklist

### Phase 1: Setup
- [ ] Create Supabase project
- [ ] Set up database tables (users, courses, notes, user_note_likes)
- [ ] Create storage bucket (notes-files)
- [ ] Configure Row Level Security policies
- [ ] Set up authentication providers

### Phase 2: Code Migration
- [ ] Install @supabase/supabase-js package
- [ ] Create Supabase client configuration
- [ ] Create service layer (supabaseService.ts)
- [ ] Migrate Login.tsx authentication
- [ ] Migrate Dashboard.tsx note loading
- [ ] Migrate UploadNotes.tsx file upload
- [ ] Migrate download functionality
- [ ] Migrate preview functionality
- [ ] Migrate delete functionality
- [ ] Migrate edit functionality
- [ ] Migrate ManageUsers.tsx user management

### Phase 3: Testing
- [ ] Test user registration
- [ ] Test user login/logout
- [ ] Test file upload (PDF & Images)
- [ ] Test file download
- [ ] Test file preview
- [ ] Test note editing
- [ ] Test note deletion
- [ ] Test admin user promotion
- [ ] Test real-time updates
- [ ] Test RLS policies

### Phase 4: Cleanup
- [ ] Remove localStorage code
- [ ] Remove mock data
- [ ] Add error handling
- [ ] Add loading states
- [ ] Optimize queries
- [ ] Add caching where needed
- [ ] Update documentation

---

## 📝 Notes

- **File Size Limit:** 10MB per file (configurable in storage bucket settings)
- **Supported Formats:** PDF, JPG, JPEG, PNG
- **Real-time:** Implement Supabase real-time subscriptions for live updates
- **Security:** All database operations protected by Row Level Security
- **Performance:** Use pagination for large note lists
- **Caching:** Consider implementing client-side caching for better UX

---

## 🔗 Resources

- [Supabase Documentation](https://supabase.com/docs)
- [Supabase Auth Guide](https://supabase.com/docs/guides/auth)
- [Supabase Storage Guide](https://supabase.com/docs/guides/storage)
- [Row Level Security](https://supabase.com/docs/guides/auth/row-level-security)
- [Real-time Subscriptions](https://supabase.com/docs/guides/realtime)

---

**Last Updated:** December 2024  
**Version:** 1.0  
**Status:** Ready for implementation
