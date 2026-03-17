# AI Engineering Standards - TypeScript Frontend Standard

## Code Standards for React/Next.js (Functional, Type-safe)

This repository defines standards for TypeScript in frontend development, focusing on React/Next.js. These standards ensure functional, type-safe, and maintainable code.

### 1. Core Principles
- **Functional Programming**: Prioritize functional components, hooks, immutability.
- **Type Safety**: Use TypeScript strict mode, avoid `any`, define interfaces/types for all data structures.
- **Clean Architecture**: Separate concerns: Components, Hooks, Services, Utils.

### 2. File Structure
```
src/
├── components/          # Reusable UI components
│   ├── Button/
│   │   ├── Button.tsx
│   │   ├── Button.test.tsx
│   │   └── index.ts
├── hooks/              # Custom hooks
├── services/           # API calls, external services
├── types/              # TypeScript type definitions
├── utils/              # Utility functions
├── pages/              # Next.js pages (if applicable)
└── styles/             # Global styles, theme
```

### 3. Naming Conventions
- **Components**: PascalCase (e.g., `UserProfile.tsx`)
- **Hooks**: camelCase with `use` prefix (e.g., `useUserData.ts`)
- **Types/Interfaces**: PascalCase with descriptive names (e.g., `UserProfileData`)
- **Files**: kebab-case for components (e.g., `user-profile.tsx`), camelCase for hooks/utils
- **Variables**: camelCase (e.g., `userName`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `API_BASE_URL`)

### 4. TypeScript Best Practices
- **Strict Mode**: Enable `"strict": true` in `tsconfig.json`
- **Interface vs Type**: Use `interface` for objects, `type` for unions/primitives
- **Generic Types**: Leverage generics for reusable components/hooks
- **Utility Types**: Use built-in types like `Partial<T>`, `Pick<T>`, `Omit<T>`

### 5. React Patterns
- **Functional Components**: Always use function declarations, not class components
- **Hooks**: Prefer custom hooks for logic reuse
- **Props**: Define prop types with interfaces, use `React.FC<Props>` sparingly
- **State Management**: Use `useState` for local state, Context/Zustand for global
- **Side Effects**: Use `useEffect` with proper dependencies

### 6. Code Style
- **Imports**: Group imports (React, third-party, local), use absolute paths
- **JSX**: One component per file, use fragments `<>` for multiple roots
- **Event Handlers**: Prefix with `handle` (e.g., `handleSubmit`)
- **Conditional Rendering**: Use ternary or `&&`, avoid complex logic in JSX

### 7. Testing Standards
- **Unit Tests**: Test components with React Testing Library
- **Coverage**: Aim for 80%+ coverage
- **Test Files**: Colocate with components (`.test.tsx`)

### 8. Performance
- **Memoization**: Use `React.memo`, `useMemo`, `useCallback` appropriately
- **Lazy Loading**: Implement code splitting with `React.lazy`
- **Bundle Analysis**: Monitor bundle size regularly

### 9. Example Code Snippets

#### Component Example
```typescript
interface UserCardProps {
  user: {
    id: number;
    name: string;
    email: string;
  };
  onEdit: (id: number) => void;
}

const UserCard: React.FC<UserCardProps> = ({ user, onEdit }) => {
  const handleEdit = useCallback(() => {
    onEdit(user.id);
  }, [user.id, onEdit]);

  return (
    <div className="user-card">
      <h3>{user.name}</h3>
      <p>{user.email}</p>
      <button onClick={handleEdit}>Edit</button>
    </div>
  );
};

export default UserCard;
```

#### Custom Hook Example
```typescript
import { useState, useEffect } from 'react';

interface UseUserDataReturn {
  data: User[] | null;
  loading: boolean;
  error: string | null;
  refetch: () => void;
}

export const useUserData = (): UseUserDataReturn => {
  const [data, setData] = useState<User[] | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  const fetchData = async () => {
    try {
      setLoading(true);
      const response = await fetch('/api/users');
      const result = await response.json();
      setData(result);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchData();
  }, []);

  return { data, loading, error, refetch: fetchData };
};
```

### 10. Linting & Formatting
- **ESLint**: Use `@typescript-eslint/recommended` rules
- **Prettier**: Configure for consistent formatting
- **Husky**: Pre-commit hooks for linting and testing

Tuân thủ standards này đảm bảo code base scalable, maintainable và dễ collaborate.