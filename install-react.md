</br>create-react-app -V </br> 

create-react-app todo-list </br> 

npm start </br> 

npm run build </br> 

npm test </br> 

npm run eject </br> 

^ 1位， ～ 2位

{
  "test-package": "^9.0.1", // 会安装 @9.3.4，即 @latest
  "test-package": "^8.5.1", // 会安装 @8，即主版本号为 8 的最后一个版本
  "test-package": "~9.3.1", // 会安装 @9.3.4，即 @latest
  "test-package": "~9.1.1", // 会安装 @9.1，即从版本号为 9.1 的最后一个版本
  "test-package": "9.3.2", // 只会安装 @9.3.2 版本
}

