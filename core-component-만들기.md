# core component 구성하는 이유
- 협업하는 과정에서 각자의 코드가 동일한 규격을 가지고 작성되기 위함이다.

## component methods
1. template
2. render
3. on(eventListener 추가해주는 메서드)
4. setState

### 작성예시
```javascript
class core {
  constructor() {
    this.target = target;
    this.eventHandler;  
    this.on();
  }

  template() {
     reuturn '';
  }

  render() {
    this.target.innerHTML = this.template();
  }

  on() {
   this.target.addEventListener('click', this.eventHandler); 
  }
  setState() {
  }
} 
```