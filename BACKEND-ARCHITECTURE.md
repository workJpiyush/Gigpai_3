# BACKEND-ARCHITECTURE.md - Flexible Backend Structure

**Project:** Gigpai  
**Version:** 1.0  
**Last Updated:** March 2025

---

## 1. Backend Service Abstraction Layer

The backend is built with a flexible architecture that supports multiple backend service providers. You can easily swap between Supabase, Firebase, Custom OAuth, or any provider.

### Abstraction Pattern

```
┌──────────────────────────────────────────────────────┐
│              Application Layer (API Routes)          │
│                 (Business Logic)                     │
└────────────────┬─────────────────────────────────────┘
                 │
┌────────────────▼─────────────────────────────────────┐
│         Service Interface (TypeScript)               │
│    (Backend-agnostic service definitions)            │
└────────┬───────────────────────────────┬─────────────┘
         │                               │
    ┌────▼──────┐                  ┌────▼──────┐
    │ Supabase  │                  │ Firebase  │
    │ Adapter   │                  │ Adapter   │
    └────┬──────┘                  └────┬──────┘
         │                               │
    ┌────▼──────────────────────────────▼──────┐
    │        Provider Implementation           │
    │  (Auth, Database, Storage, Realtime)     │
    └──────────────────────────────────────────┘
```

---

## 2. Service Interfaces

### Authentication Service Interface

```typescript
// services/auth.interface.ts
export interface IAuthService {
  // User Registration
  register(email: string, password: string, metadata?: object): Promise<{
    user: User;
    access_token: string;
    refresh_token: string;
  }>;

  // User Login
  login(email: string, password: string): Promise<{
    user: User;
    access_token: string;
    refresh_token: string;
  }>;

  // OAuth Integration
  loginWithOAuth(provider: 'google' | 'linkedin', code: string): Promise<{
    user: User;
    access_token: string;
  }>;

  // Token Management
  refreshToken(refresh_token: string): Promise<string>;
  verifyToken(token: string): Promise<User>;
  revokeToken(token: string): Promise<void>;

  // Password Management
  resetPassword(email: string): Promise<void>;
  updatePassword(userId: string, newPassword: string): Promise<void>;

  // Session Management
  logout(userId: string): Promise<void>;
  getCurrentUser(token: string): Promise<User>;
}
```

### Database Service Interface

```typescript
// services/database.interface.ts
export interface IDatabaseService {
  // User/Profile Operations
  createProfile(userId: string, profile: Partial<UserProfile>): Promise<UserProfile>;
  getProfile(userId: string): Promise<UserProfile>;
  updateProfile(userId: string, updates: Partial<UserProfile>): Promise<UserProfile>;
  deleteProfile(userId: string): Promise<void>;

  // Query Operations
  query<T>(table: string, filters?: Record<string, any>): Promise<T[]>;
  queryOne<T>(table: string, id: string): Promise<T | null>;
  
  // Create/Update/Delete
  create<T>(table: string, data: Partial<T>): Promise<T>;
  update<T>(table: string, id: string, updates: Partial<T>): Promise<T>;
  delete(table: string, id: string): Promise<void>;

  // Bulk Operations
  bulkCreate<T>(table: string, items: Partial<T>[]): Promise<T[]>;
  bulkUpdate(table: string, items: { id: string; data: any }[]): Promise<void>;

  // Search & Filters
  search<T>(table: string, query: string, fields: string[]): Promise<T[]>;
  count(table: string, filters?: Record<string, any>): Promise<number>;

  // Transaction Support
  transaction(callback: () => Promise<void>): Promise<void>;
}
```

### Storage Service Interface

```typescript
// services/storage.interface.ts
export interface IStorageService {
  // File Upload
  uploadFile(bucket: string, path: string, file: File): Promise<{
    url: string;
    path: string;
    size: number;
  }>;

  // File Download
  downloadFile(bucket: string, path: string): Promise<Blob>;

  // File Deletion
  deleteFile(bucket: string, path: string): Promise<void>;

  // Generate Signed URL
  getSignedUrl(bucket: string, path: string, expiresIn: number): Promise<string>;

  // List Files
  listFiles(bucket: string, prefix?: string): Promise<{ name: string; size: number }[]>;
}
```

### Real-Time Service Interface

```typescript
// services/realtime.interface.ts
export interface IRealtimeService {
  // Subscribe to changes
  subscribe(
    channel: string,
    event: string,
    callback: (payload: any) => void
  ): () => void;  // Returns unsubscribe function

  // Publish events
  publish(channel: string, event: string, payload: any): Promise<void>;

  // Real-time document updates
  watchDocument(
    table: string,
    id: string,
    callback: (doc: any) => void
  ): () => void;

  // Real-time list updates
  watchList(
    table: string,
    filters: Record<string, any>,
    callback: (items: any[]) => void
  ): () => void;
}
```

---

## 3. Supabase Adapter Implementation

### Auth Adapter (Supabase)

```typescript
// adapters/supabase/auth.adapter.ts
import { createClient, SupabaseClient } from '@supabase/supabase-js';
import type { IAuthService, User } from '@/services';

export class SupabaseAuthAdapter implements IAuthService {
  private client: SupabaseClient;

  constructor() {
    this.client = createClient(
      process.env.SUPABASE_URL!,
      process.env.SUPABASE_SERVICE_ROLE_KEY!
    );
  }

  async register(
    email: string,
    password: string,
    metadata?: object
  ): Promise<{ user: User; access_token: string; refresh_token: string }> {
    const { data, error } = await this.client.auth.admin.createUser({
      email,
      password,
      email_confirm: true,
      user_metadata: metadata,
    });

    if (error) throw error;

    return {
      user: { id: data.user.id, email: data.user.email! },
      access_token: '',
      refresh_token: '',
    };
  }

  async login(
    email: string,
    password: string
  ): Promise<{ user: User; access_token: string; refresh_token: string }> {
    const { data, error } = await this.client.auth.signInWithPassword({
      email,
      password,
    });

    if (error) throw error;

    return {
      user: { id: data.user.id, email: data.user.email! },
      access_token: data.session?.access_token!,
      refresh_token: data.session?.refresh_token!,
    };
  }

  async loginWithOAuth(
    provider: 'google' | 'linkedin',
    code: string
  ): Promise<{ user: User; access_token: string }> {
    // OAuth implementation
    const { data, error } = await this.client.auth.signInWithIdToken({
      provider,
      token: code,
    });

    if (error) throw error;

    return {
      user: { id: data.user.id, email: data.user.email! },
      access_token: data.session?.access_token!,
    };
  }

  async refreshToken(refresh_token: string): Promise<string> {
    const { data, error } = await this.client.auth.refreshSession({
      refresh_token,
    });

    if (error) throw error;
    return data.session?.access_token!;
  }

  async verifyToken(token: string): Promise<User> {
    const { data, error } = await this.client.auth.getUser(token);
    if (error) throw error;

    return { id: data.user.id, email: data.user.email! };
  }

  // ... other methods
}
```

### Database Adapter (Supabase)

```typescript
// adapters/supabase/database.adapter.ts
import { createClient, SupabaseClient } from '@supabase/supabase-js';
import type { IDatabaseService } from '@/services';

export class SupabaseDatabaseAdapter implements IDatabaseService {
  private client: SupabaseClient;

  constructor() {
    this.client = createClient(
      process.env.SUPABASE_URL!,
      process.env.SUPABASE_SERVICE_ROLE_KEY!
    );
  }

  async createProfile(
    userId: string,
    profile: Partial<UserProfile>
  ): Promise<UserProfile> {
    const { data, error } = await this.client
      .from('profiles')
      .insert([{ user_id: userId, ...profile }])
      .select()
      .single();

    if (error) throw error;
    return data;
  }

  async getProfile(userId: string): Promise<UserProfile> {
    const { data, error } = await this.client
      .from('profiles')
      .select()
      .eq('user_id', userId)
      .single();

    if (error) throw error;
    return data;
  }

  async query<T>(table: string, filters?: Record<string, any>): Promise<T[]> {
    let query = this.client.from(table).select();
    
    if (filters) {
      for (const [key, value] of Object.entries(filters)) {
        query = query.eq(key, value);
      }
    }

    const { data, error } = await query;
    if (error) throw error;
    return data as T[];
  }

  async search<T>(
    table: string,
    query: string,
    fields: string[]
  ): Promise<T[]> {
    // Use full-text search via Postgres operators
    const { data, error } = await this.client
      .from(table)
      .select()
      .textSearch(fields[0], query);

    if (error) throw error;
    return data as T[];
  }

  // ... other methods
}
```

### Storage Adapter (Supabase)

```typescript
// adapters/supabase/storage.adapter.ts
import { createClient, SupabaseClient } from '@supabase/supabase-js';
import type { IStorageService } from '@/services';

export class SupabaseStorageAdapter implements IStorageService {
  private client: SupabaseClient;

  constructor() {
    this.client = createClient(
      process.env.SUPABASE_URL!,
      process.env.SUPABASE_SERVICE_ROLE_KEY!
    );
  }

  async uploadFile(
    bucket: string,
    path: string,
    file: File
  ): Promise<{ url: string; path: string; size: number }> {
    const { data, error } = await this.client.storage
      .from(bucket)
      .upload(path, file);

    if (error) throw error;

    const url = this.client.storage
      .from(bucket)
      .getPublicUrl(path).data.publicUrl;

    return {
      url,
      path: data.path,
      size: file.size,
    };
  }

  async getSignedUrl(
    bucket: string,
    path: string,
    expiresIn: number
  ): Promise<string> {
    const { data, error } = await this.client.storage
      .from(bucket)
      .createSignedUrl(path, expiresIn);

    if (error) throw error;
    return data.signedUrl;
  }

  // ... other methods
}
```

### Realtime Adapter (Supabase)

```typescript
// adapters/supabase/realtime.adapter.ts
import { createClient, SupabaseClient } from '@supabase/supabase-js';
import type { IRealtimeService } from '@/services';

export class SupabaseRealtimeAdapter implements IRealtimeService {
  private client: SupabaseClient;
  private subscriptions: Map<string, any> = new Map();

  constructor() {
    this.client = createClient(
      process.env.SUPABASE_URL!,
      process.env.SUPABASE_SERVICE_ROLE_KEY!
    );
  }

  subscribe(
    channel: string,
    event: string,
    callback: (payload: any) => void
  ): () => void {
    const key = `${channel}:${event}`;
    
    const subscription = this.client
      .channel(channel)
      .on('postgres_changes', { event, schema: 'public' }, callback)
      .subscribe();

    this.subscriptions.set(key, subscription);

    // Return unsubscribe function
    return () => {
      this.client.removeChannel(subscription);
      this.subscriptions.delete(key);
    };
  }

  async publish(channel: string, event: string, payload: any): Promise<void> {
    await this.client.channel(channel).send({
      type: 'broadcast',
      event,
      payload,
    });
  }

  // ... other methods
}
```

---

## 4. Firebase Adapter Implementation

### Firebase Auth Adapter

```typescript
// adapters/firebase/auth.adapter.ts
import { initializeApp } from 'firebase/app';
import { getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword } from 'firebase/auth';
import type { IAuthService } from '@/services';

export class FirebaseAuthAdapter implements IAuthService {
  private auth;

  constructor() {
    const app = initializeApp({
      apiKey: process.env.FIREBASE_API_KEY,
      authDomain: process.env.FIREBASE_AUTH_DOMAIN,
      projectId: process.env.FIREBASE_PROJECT_ID,
    });
    this.auth = getAuth(app);
  }

  async register(
    email: string,
    password: string,
    metadata?: object
  ): Promise<{ user: User; access_token: string; refresh_token: string }> {
    const userCredential = await createUserWithEmailAndPassword(
      this.auth,
      email,
      password
    );

    const token = await userCredential.user.getIdToken();
    
    return {
      user: { id: userCredential.user.uid, email: userCredential.user.email! },
      access_token: token,
      refresh_token: userCredential.user.refreshToken,
    };
  }

  async login(
    email: string,
    password: string
  ): Promise<{ user: User; access_token: string; refresh_token: string }> {
    const userCredential = await signInWithEmailAndPassword(
      this.auth,
      email,
      password
    );

    const token = await userCredential.user.getIdToken();

    return {
      user: { id: userCredential.user.uid, email: userCredential.user.email! },
      access_token: token,
      refresh_token: userCredential.user.refreshToken,
    };
  }

  // ... other methods
}
```

### Firebase Firestore Adapter

```typescript
// adapters/firebase/database.adapter.ts
import { getFirestore, collection, doc, getDoc, setDoc, query, where, getDocs } from 'firebase/firestore';
import type { IDatabaseService } from '@/services';

export class FirebaseDatabaseAdapter implements IDatabaseService {
  private db;

  constructor() {
    this.db = getFirestore();
  }

  async createProfile(
    userId: string,
    profile: Partial<UserProfile>
  ): Promise<UserProfile> {
    const profileRef = doc(this.db, 'profiles', userId);
    const profileData = { user_id: userId, ...profile, created_at: new Date() };
    
    await setDoc(profileRef, profileData);
    return profileData as UserProfile;
  }

  async query<T>(table: string, filters?: Record<string, any>): Promise<T[]> {
    let q = collection(this.db, table);
    
    if (filters) {
      const conditions = Object.entries(filters)
        .map(([key, value]) => where(key, '==', value));
      q = query(q, ...conditions);
    }

    const snapshot = await getDocs(q);
    return snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() } as T));
  }

  // ... other methods
}
```

---

## 5. Service Factory Pattern

### Instantiate Services Based on Config

```typescript
// lib/services.factory.ts
import type { IAuthService, IDatabaseService, IStorageService, IRealtimeService } from '@/services';
import { SupabaseAuthAdapter } from '@/adapters/supabase/auth.adapter';
import { SupabaseDatabaseAdapter } from '@/adapters/supabase/database.adapter';
import { FirebaseAuthAdapter } from '@/adapters/firebase/auth.adapter';
import { FirebaseDatabaseAdapter } from '@/adapters/firebase/database.adapter';

type BackendProvider = 'supabase' | 'firebase' | 'custom';

export class ServiceFactory {
  private static provider: BackendProvider = (process.env.BACKEND_PROVIDER || 'supabase') as BackendProvider;

  static createAuthService(): IAuthService {
    switch (this.provider) {
      case 'firebase':
        return new FirebaseAuthAdapter();
      case 'supabase':
      default:
        return new SupabaseAuthAdapter();
    }
  }

  static createDatabaseService(): IDatabaseService {
    switch (this.provider) {
      case 'firebase':
        return new FirebaseDatabaseAdapter();
      case 'supabase':
      default:
        return new SupabaseDatabaseAdapter();
    }
  }

  static createStorageService(): IStorageService {
    switch (this.provider) {
      case 'supabase':
        return new SupabaseStorageAdapter();
      // Add Firebase storage adapter
      default:
        return new SupabaseStorageAdapter();
    }
  }

  static setProvider(provider: BackendProvider) {
    this.provider = provider;
  }
}

// Usage in API routes
export const authService = ServiceFactory.createAuthService();
export const dbService = ServiceFactory.createDatabaseService();
export const storageService = ServiceFactory.createStorageService();
```

---

## 6. Backend Environment Configuration

### .env.example

```bash
# Backend Provider Selection
BACKEND_PROVIDER=supabase  # Options: supabase, firebase, custom

# ===== SUPABASE CONFIGURATION =====
SUPABASE_URL=https://[project-id].supabase.co
SUPABASE_ANON_KEY=eyJhbGc...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...
SUPABASE_JWT_SECRET=super-secret-key

# ===== FIREBASE CONFIGURATION =====
FIREBASE_API_KEY=AIzaSy...
FIREBASE_AUTH_DOMAIN=gigpai.firebaseapp.com
FIREBASE_PROJECT_ID=gigpai-prod
FIREBASE_STORAGE_BUCKET=gigpai-prod.appspot.com
FIREBASE_MESSAGING_SENDER_ID=123456789
FIREBASE_APP_ID=1:123456789:web:abc123

# ===== EXTERNAL SERVICES =====
GEMINI_API_KEY=AIzaSyAchNNFU3-QjVlxqs4JQLPaYaz5HGXQszA
SENDGRID_API_KEY=SG.xxxx...
MAPBOX_ACCESS_TOKEN=pk_test_...

# ===== LLM CONFIGURATION =====
LLM_PROVIDER=gemini  # Options: gemini, anthropic
GEMINI_MODEL=gemini-2.0-flash
```

---

## 7. API Route Examples

### Authentication Endpoint

```typescript
// pages/api/auth/register.ts
import { NextApiRequest, NextApiResponse } from 'next';
import { authService } from '@/lib/services.factory';
import { validateEmail, validatePassword } from '@/lib/validation';

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Method not allowed' });
  }

  try {
    const { email, password, full_name } = req.body;

    // Validation
    if (!validateEmail(email)) {
      return res.status(400).json({ error: 'Invalid email format' });
    }
    if (!validatePassword(password)) {
      return res.status(400).json({ error: 'Password too weak' });
    }

    // Use abstracted auth service (works with any provider!)
    const result = await authService.register(email, password, { full_name });

    res.status(201).json(result);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
}
```

### Job Posting Endpoint

```typescript
// pages/api/jobs/index.ts
import { NextApiRequest, NextApiResponse } from 'next';
import { dbService } from '@/lib/services.factory';
import { verifyAuth } from '@/lib/middleware/auth';

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  const user = await verifyAuth(req);
  if (!user) return res.status(401).json({ error: 'Unauthorized' });

  if (req.method === 'POST') {
    try {
      const jobData = req.body;
      
      // Create job using abstracted database service
      const job = await dbService.create('jobs', {
        ...jobData,
        company_id: user.company_id,
        created_at: new Date(),
      });

      res.status(201).json(job);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  } else if (req.method === 'GET') {
    try {
      const jobs = await dbService.query('jobs', {
        status: 'published',
      });

      res.status(200).json(jobs);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }
}
```

---

## 8. Switching Backend Providers

### To switch from Supabase to Firebase:

```bash
# 1. Update environment variable
BACKEND_PROVIDER=firebase

# 2. Update configuration variables
FIREBASE_API_KEY=...
FIREBASE_PROJECT_ID=...

# 3. Restart server
npm run dev

# That's it! All API routes automatically use Firebase adapters
```

---

## Document Control

**Version:** 1.0  
**Last Updated:** March 2025  
**Supported Providers:** Supabase, Firebase, Custom
