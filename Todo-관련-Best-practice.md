## 1. Context API 사용
#### Best Practice
Context API 를 사용한 TodoProvider 컴포넌트를 생성하여 로직과 상태를 하위 컴포넌트에 전달

#### Best Practice 선정 이유
- 할일 목록에 대한 CRUD 연산을 수행하는 비즈니스 로직을 한 곳(```TodoProvider```)에서 관리할 수 있음
- UI 와 비즈니스 로직을 분리할 수 있음
- Prop drilling 을 피하고 유연하게 상태와 이벤트 핸들러를 전달할 수 있음

```javascript
// TodoProvider.tsx
export function TodoProvider({ children }: PropsWithChildren) {
  const [todos, setTodos] = useState<Todo[]>([]);

  useEffect(() => {
    api.getTodos().then(setTodos).catch(console.error);
  }, []);

  const onTodoAdder = async (todo: string) => {
    try {
      const newTodo = await api.createTodo(todo);
      if (newTodo) {
        setTodos((prev) => prev.concat(newTodo));
      }
    } catch (error) {
      alert('생성에 실패했습니다!');
    }
  };

  const onTodoDelete = async (todoId: number) => {
    try {
      await api.deleteTodo(todoId);
      setTodos((prev) => prev.filter((todo) => todo.id !== todoId));
    } catch (error) {
      alert('삭제에 실패했습니다!');
    }
  };

  const onTodoUpdate = async (todo: Todo) => {
    try {
      const updatedTodo = await api.updateTodo(todo.id, todo.todo, todo.isCompleted);
      setTodos((prev) => prev.map((todo) => (todo.id === updatedTodo.id ? updatedTodo : todo)));
    } catch (error) {
      alert('수정에 실패했습니다!');
    }
  };

  return (
    <TodoContext.Provider value={{ todos, onTodoAdder, onTodoUpdate, onTodoDelete }}>{children}</TodoContext.Provider>
  );
}

```

## 2. Todo 컴포넌트 구성
#### Best Practice
Todo 컴포넌트를 ```TodoCreator```, ```TodoList```, ```TodoItem```, ```TodoItemEditor```, ```TodoItemViewer``` 로 분리하여 구성

#### Best Practice 선정 이유
- 책임에 따라 컴포넌트를 분리함으로써 하나의 컴포넌트가 명확하고 독립적인 책임을 갖게 되고, 관심사를 분리할 수 있음

```javascript
// TodoPage.tsx
// 분리된 컴포넌트들을 Provider로 감싸 렌더링
export function TodoPage() {
  return (
    <TodoProvider>
      <TodoCreator />
      <TodoList />
    </TodoProvider>
  );
}
```
```javascript
// TodoItem.tsx
// view/edit mode 에 따라 렌더링할 컴포넌트를 결정
export function TodoItem({ todo }: TodoItemProps) {
  const [viewMode, setViewMode] = useState(true);

  return (
    <TodoItemWrapper>
      {viewMode ? (
        <TodoItemViewer todo={todo} onChangeEditMode={() => setViewMode(false)} />
      ) : (
        <TodoItemEditor todo={todo} onChangeViewMode={() => setViewMode(true)} />
      )}
    </TodoItemWrapper>
  );
}
```
```javascript
// TodoCreator.tsx
// 새로운 할 일 목록을 추가하는 역할 수행
export function TodoCreator() {
  const { onTodoAdder } = useTodo();
  const [todo, setTodo] = useState('');

  const handleChange = (event: ChangeEvent<HTMLInputElement>) => {
    setTodo(event.target.value);
  };

  const handleSubmit = (event: FormEvent<HTMLFormElement>) => {
    event.preventDefault();
    if (!todo.trim()) return;

    onTodoAdder(todo);
    setTodo('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input data-testid="new-todo-input" value={todo} onChange={handleChange} autoFocus required />
      <button type="submit" data-testid="new-todo-add-button">
        추가
      </button>
    </form>
  );
}
```


