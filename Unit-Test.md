### 教學

使用 serverless 架構 unit test 的時候可能會遇見的問題有以下幾種:

- 這些我們寫的 lambda function 有可能會做單獨測試，或是好幾個串起來做整合性的測試。
- 每個 lambda function 都是基於網路，所以比較難模擬在本地端。
- 有些 lambda function 可以被用 event-driven 的方式啟動，比較難模擬出來。

要讓unit test 可以順利被進行，要思考以下幾點

- 商業邏輯要與[FaaS](http://searchcloudapplications.techtarget.com/definition/FaaS-Framework-as-a-Service) provider 分開，可重使用以及方便測試
- 當我們把商業邏輯拆出來之後，我們就可以用傳統的 unit test 來呼叫我們的商業邏輯進行測試。
- 而且可以很方便的組合不同的商業邏輯進行整合測試

我們來看看以下一個不好的範例

```javascript
const db = require('db').connect();
const mailer = require('mailer');

module.exports.saveUser = (event, context, callback) => {
  const user = {
    email: event.email,
    created_at: Date.now()
  }

  db.saveUser(user, function (err) {
    if (err) {
      callback(err);
    } else {
      mailer.sendWelcomeEmail(event.email);
      callback();
    }
  });
};
```

這是一個我們常用的寫法，但是如果我們想要測試這支程式會遇到兩個問題
1. 整個程式依賴於 `db`, `mailer` 兩個套件
2. 整個程式依賴於 FaaS 框架之中(我們還要去模擬lambda event，這可能需要用到第三方套件來幫助我們，例如 `lambda-tester`, `lambda-local`)

我們現在要做的就是把商業邏輯跟 FaaS 還有 liberary 抽出來，會變成以下的範例

user.js
```
class Users {
  constructor(db, mailer) {
    this.db = db;
    this.mailer = mailer;
  }

  save(email, callback) {
    const user = {
      email: email,
      created_at: Date.now()
    }

    this.db.saveUser(user, function (err) {
      if (err) {
        callback(err);
      } else {
        this.mailer.sendWelcomeEmail(email);
        callback();
      }
  });
  }
}

module.exports = Users;
```

```
const db = require('db').connect();
const mailer = require('mailer');
const Users = require('users.js');

let users = new Users(db, mailer);

module.exports.saveUser = (event, context, callback) => {
  users.save(event.email, callback);
};
```

現在我們就可以單獨對 `user.js` 做 unit test，套件就可以用 mock 的方式塞入，確認最後有沒有呼叫即可。

---

### 測試使用工具介紹

我們使用 [mocha](https://mochajs.org) 來當作 unit test 的框架，原因就是因為 mocha 對於其他套件的整合性高而且簡單使用。[chai](http://chaijs.com/) 提供判斷測試項目是否正確 `expect` 的功能，而 [sinon](http://sinonjs.org/) 幫助我們模擬相依套件的注入。

### 測試撰寫方式

每個 lambda function 都被我們抽成了三個檔案如下，例如 create 這個功能，我們把商業邏輯單獨抽出來變成 `createService.js` ，而 `createApi.js `只負責引用 service 裡面的內容，並沒有商業邏輯在內，測試的內容則是寫在 `create.test.js`內

```
.
├── create
│   ├── create.test.js
│   ├── createApi.js
│   └── createService.js
```


