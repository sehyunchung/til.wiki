## String Methods
### `String.prototype.slice()`
문자열을 잘라내는 메소드이다. 기본형은 `str.slice(beginIndex[, endIndex])`, 리턴값은 새 문자열이다.
```js
'String'.slice(0, 2); // 'St'
```
||beginIndex | endIndex|
|---|---|---|
|음수일 경우|str.length + beginIndex로 취급함|str.length + endIndex로 취급함|
|str.length와 같거나 클 경우|빈 문자열을 반환함|str.length와 같은 결과|