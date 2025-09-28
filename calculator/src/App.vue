<script>
export default {
  data() {
    return {
      output: null,   // 화면 노출 숫자
      prev: null,     // 이전 입력값 OR 연산 결과
      cur: null,      // 현재 입력값
      operator: null, // 연산자
      operatorActions: {
        '+': (a, b) => a + b,
        '-': (a, b) => a - b,
        '*': (a, b) => a * b,
        '/': (a, b) => a / b,
      }
    };
  },
  methods : {
    clear() {
      this.output = null;
      this.prev = null;
      this.cur = null;
      this.operator = null;
    },
    calculate(clickedValue) {
      // validation
      // 1. 맨 처음, 연산자부터 클릭한 경우
      if(!this.cur && !this.prev) {
        alert('Please click the number first.')
        return;
      }
      // 2. 연산자를 연속해서 클릭한 경우
      if(this.operator !== '' && !this.cur) {
        alert("You can't click the operator consecutively.")
        return;
      }
      // 3. =연산자를 연속해서 클릭한 경우
      if(clickedValue === '=' && this.prev === this.cur) {
        return;
      }

      this.cur = Number(this.cur);

      if(this.operator !== null) {
        this.prev = this.operatorActions[this.operator](this.prev, this.cur);

        if(clickedValue === '=') {
          this.output = this.prev;
          this.operator = null;
          this.cur = this.prev;
        } else {
          this.output = null;
          this.cur = null;
          this.operator = clickedValue;
        } 
      } else {
        this.output = null;
        this.operator = clickedValue;
        this.prev = this.cur;
        this.cur = null;
      }
    },
    userInput(clickedValue) {
      this.cur = this.cur === null ? clickedValue : (this.cur += clickedValue);
      this.output = this.cur;
    },
    operation(e) {
      const clickedValue = e.currentTarget.value;
      if(clickedValue === 'C') {
        this.clear();
      } else if(e.target.className.includes('operator')) {
        this.calculate(clickedValue);
      } else {
        this.userInput(clickedValue);
      }
    },
  },
}
</script>
<template>
  <div class="calculator">
      <form name="forms">
        <input v-model="output" type="text" name="output" readonly />
        <input type="button" class="clear" value="C" @click="operation" />
        <input type="button" class="operator" value="/" @click="operation" />
        <input type="button" value="1" @click="operation" />
        <input type="button" value="2" @click="operation" />
        <input type="button" value="3" @click="operation" />
        <input type="button" class="operator" value="*" @click="operation" />
        <input type="button" value="4" @click="operation" />
        <input type="button" value="5" @click="operation" />
        <input type="button" value="6" @click="operation" />
        <input type="button" class="operator" value="+" @click="operation" />
        <input type="button" value="7" @click="operation" />
        <input type="button" value="8" @click="operation" />
        <input type="button" value="9" @click="operation" />
        <input type="button" class="operator" value="-" @click="operation" />
        <input type="button" class="dot" value="." @click="operation" />
        <input type="button" value="0" @click="operation" />
        <input type="button" class="operator result" value="=" @click="operation" />
      </form>
    </div>
</template>
<style>
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  body {
    background-color: #ffffff;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
  }

  .calculator {
    width: 287px;
    border: 1px solid #333;
    background-color: #ccc;
    padding: 5px;
  }

  .calculator form {
    display: grid;
    grid-template-columns: repeat(4, 65px);
    grid-auto-rows: 65px;
    grid-gap: 5px;
  }

  .calculator form input {
    border: 2px solid #333;
    cursor: pointer;
    font-size: 19px;
  }

  .calculator form input:hover {
    box-shadow: 1px 1px 2px #333;
  }

  .calculator form .clear {
    background-color: #ed4848;
  }

  .calculator form .operator {
    background-color: orange;
  }

  .calculator form .dot {
    background-color: green;
  }

  .calculator form input[type='text'] {
    grid-column: span 4;
    text-align: right;
    padding: 0 10px;
  }

  .calculator form .clear {
    grid-column: span 3;
  }

  .calculator form .result {
    grid-column: span 2;
  }
</style>

