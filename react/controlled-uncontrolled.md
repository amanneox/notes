# Controlled vs Uncontrolled Components

## Controlled Components

The React component controls the form element's value via state. The single source of truth is React state.

```javascript
function ControlledForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log({ name, email }); // Always have current values
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={name}               // React controls the value
        onChange={(e) => setName(e.target.value)}  // Every keystroke updates state
      />
      <input
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

**Why controlled?**
- Instant validation on every keystroke
- Conditionally disable submit button
- Enforce input format (e.g., phone number masking)
- Dynamic form behavior (show/hide fields based on input)

### Real-World: Input Formatting

```javascript
function PhoneInput() {
  const [phone, setPhone] = useState('');

  const formatPhone = (value) => {
    const digits = value.replace(/\D/g, '').slice(0, 10);
    if (digits.length <= 3) return digits;
    if (digits.length <= 6) return `(${digits.slice(0, 3)}) ${digits.slice(3)}`;
    return `(${digits.slice(0, 3)}) ${digits.slice(3, 6)}-${digits.slice(6)}`;
  };

  return (
    <input
      value={phone}
      onChange={(e) => setPhone(formatPhone(e.target.value))}
      placeholder="(555) 123-4567"
    />
  );
}
```

### Real-World: Instant Validation

```javascript
function SignupForm() {
  const [password, setPassword] = useState('');
  const [errors, setErrors] = useState({});

  const validate = (value) => {
    const errs = {};
    if (value.length < 8) errs.length = 'Must be 8+ characters';
    if (!/[A-Z]/.test(value)) errs.uppercase = 'Need uppercase letter';
    if (!/[0-9]/.test(value)) errs.number = 'Need a number';
    return errs;
  };

  const handleChange = (e) => {
    const val = e.target.value;
    setPassword(val);
    setErrors(validate(val));
  };

  return (
    <div>
      <input type="password" value={password} onChange={handleChange} />
      {Object.values(errors).map((err, i) => (
        <p key={i} style={{ color: 'red' }}>{err}</p>
      ))}
    </div>
  );
}
```

---

## Uncontrolled Components

The DOM itself holds the form state. You read values using refs when you need them.

```javascript
function UncontrolledForm() {
  const nameRef = useRef();
  const emailRef = useRef();

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log({
      name: nameRef.current.value,   // Read from DOM when needed
      email: emailRef.current.value
    });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} defaultValue="" />   {/* defaultValue, not value */}
      <input ref={emailRef} defaultValue="" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

**Why uncontrolled?**
- Simpler for basic forms
- Better performance (no re-render on every keystroke)
- Integrating with non-React code or third-party DOM libraries
- File inputs (`<input type="file" />` is always uncontrolled)

### File Input (Always Uncontrolled)

```javascript
function FileUpload() {
  const fileRef = useRef();

  const handleSubmit = (e) => {
    e.preventDefault();
    const file = fileRef.current.files[0];
    console.log('Selected file:', file.name);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="file" ref={fileRef} />
      {/* Cannot set value on file inputs - always uncontrolled */}
      <button type="submit">Upload</button>
    </form>
  );
}
```

---

## Side-by-Side Comparison

| Feature | Controlled | Uncontrolled |
|---------|-----------|-------------|
| Source of truth | React state | DOM |
| Value access | Always available in state | Read via ref on demand |
| Validation | On every change | On submit |
| Re-renders | On every keystroke | None from typing |
| Conditional logic | Easy (disable button, show/hide) | Harder |
| Performance | More re-renders | Fewer re-renders |
| File inputs | Not possible | Only option |
| Form libraries | React Hook Form (hybrid) | Native FormData |

---

## Interview Question: "When would you use each?"

**Controlled**: Most cases. Any time you need:
- Real-time validation
- Dynamic form behavior
- Formatted inputs
- Conditional submit button

**Uncontrolled**: When you need:
- Simple forms where you only care about values on submit
- File uploads
- Integration with non-React libraries
- Performance-sensitive forms with many fields

---

## Hybrid: React Hook Form Approach

```javascript
// React Hook Form uses uncontrolled inputs by default for performance
// but gives you controlled-like features
import { useForm } from 'react-hook-form';

function HybridForm() {
  const { register, handleSubmit, watch, formState: { errors } } = useForm();

  const onSubmit = (data) => console.log(data);

  // watch gives you controlled-like reactivity when needed
  const watchPassword = watch('password');

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email', { required: 'Email is required' })} />
      {errors.email && <span>{errors.email.message}</span>}

      <input
        type="password"
        {...register('password', { minLength: { value: 8, message: '8+ chars' } })}
      />
      {errors.password && <span>{errors.password.message}</span>}

      <button type="submit">Submit</button>
    </form>
  );
}
```

---

## Key Takeaways

- **Controlled** = React state is the source of truth (`value` + `onChange`)
- **Uncontrolled** = DOM is the source of truth (`defaultValue` + `ref`)
- Default to controlled for most use cases
- File inputs are always uncontrolled
- React Hook Form offers a performant hybrid approach
