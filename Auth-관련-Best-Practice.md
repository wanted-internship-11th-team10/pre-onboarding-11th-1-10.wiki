> 로그인 / 회원가입 페이지

## 1. 라우터에서 로그인 여부에 따른 리다이렉트 처리 (Guard)
#### Best Practice 선정 이유
- 보호가 필요한 route들을 하나의 Outlet으로 감싸주어 코드 중복을 막아주고 간결하게 작성했다.
- 라우팅은 url 별로 페이지를 렌더링만 담당하도록 Routes 에서 관리
- 로그인 유무에 따른 Redirect (`PrivateRotues/AuthRedirect`) 컴포넌트를 정의 후 각 상황에 맞게 관리할 수 있도록 구현

```tsx
export function AuthRedirect({ redirectPath }: AuthRedirectProps) {
  const { isLogin } = useAuth();
  return isLogin ? <Navigate to={redirectPath} replace /> : <Outlet />;
}

export function PrivateRoutes({ redirectPath }: PrivateRoutesProps) {
  const { isLogin } = useAuth();
  return isLogin ? <Outlet /> : <Navigate to={redirectPath} replace />;
}

export const Routes = () => {
  return (
    <ReactRouterRoutes>
      <Route element={<AuthRedirect redirectPath="/todo" />}>
        <Route path="/signup" element={<SignupPage />} />
        <Route path="/signin" element={<SigninPage />} />
      </Route>

      <Route element={<PrivateRoutes redirectPath="/signin" />}>
        <Route path="/todo" element={<TodoPage />} />
      </Route>

      <Route path="/" element={<Navigate to="/todo" replace />} />
      <Route path="*" element={<div>Not Found Page</div>} />
    </ReactRouterRoutes>
  );
};

export type RoutePath = '/signup' | '/signin' | '/todo';

```

## 2. 재사용 가능한 Sign Form 
#### Best Practice 선정 이유
- 재사용 가능한 Form UI 를 구현하여 재사용한 점이 좋았다.
- UI와 기능 로직을 분리시켜 관심사에 맞는 파일을 만든 점이 좋았다.
- onSubmit 과 같은 기능들은 사용하는 곳에서 정의하여 유연하게 동작하도록 한점이 좋았다.

```tsx
// AuthForm.tsx
export const AuthForm = ({ testId, title, onSubmit }: AuthFormProps) => {
  const { email, password, isValid, onChange } = useSign();

  const handleSubmit: FormEventHandler<HTMLFormElement> = (e) => {
    e.preventDefault();

    if (isValid) {
      onSubmit(email, password);
    }
  };

  return (
    <Form onSubmit={handleSubmit}>
      <H2>{title}</H2>
      <label htmlFor="email">Email:</label>
      <Input
        data-testid="email-input"
        id="email"
        type="text"
        name="email"
        value={email}
        onChange={onChange}
        placeholder="example@domain.com"
        autoFocus
      />
      <label htmlFor="password">Password:</label>
      <Input
        data-testid="password-input"
        id="password"
        type="password"
        name="password"
        value={password}
        onChange={onChange}
      />
      <div>
        <Button data-testid={`${testId}-button`} type="submit" disabled={!isValid}>
          {title}
        </Button>
      </div>
    </Form>
  );
};

// useSign.ts
export function useSign() {
  const [value, setValue] = useState({
    email: '',
    password: '',
  });

  const onChange = (event: ChangeEvent<HTMLInputElement>) => {
    const name = event.currentTarget.name;
    const value = event.target.value;

    setValue((prev) => ({
      ...prev,
      [name]: value,
    }));
  };

  const email = value.email;
  const password = value.password;
  const isValid = checkValid(email, password);

  return { email, password, isValid, onChange };
}

function checkValid(email: string, password: string) {
  return !(!email.includes('@') || password.length < 8);
}
```

## 3. api 통신
#### Best Practice 선정 이유
- axios.create 를 통해 도메인별 baseURL을 설정한 것이 좋았다. 이후 기능이 늘어나더라도 확장성이 좋을 것이라고 생각했다.
- axios default 속성을 정의하지 않아 axios 전역이 오염되지 않은 점이 좋았다.
- header 에 jwt 토큰을 주입을 interceptors.request 를 통해 적용한 점이 좋았다.

```ts
import axios from 'axios';
import { useAuth } from '../hooks';

export const client = axios.create({
  baseURL: 'https://www.pre-onboarding-selection-task.shop',
  headers: {
    'Content-Type': 'application/json',
  },
});

client.interceptors.request.use((config) => {
  const { isLogin, token } = useAuth();

  if (isLogin) config.headers['Authorization'] = `Bearer ${token}`;

  return config;
});

```