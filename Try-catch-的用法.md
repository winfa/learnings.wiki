## 典型的用法
```
try {
  callService();
} catch(ex) {
  handleException();
  throw exception;
}
```
### 1. Catch 后是否需要 throw exception？
