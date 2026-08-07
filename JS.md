1. Реализация flatten (без использования `Array.prototype.flat()`). Написать функцию flatten, которая принимает массив с произвольной вложенностью и возвращает "плоский" массив, содержащий все элементы на одном уровне.
<img width="481" height="67" alt="image" src="https://github.com/user-attachments/assets/faac2e17-ba8b-4e7c-aca0-2a8f75e05098" />

Рекурсивный подход:

<img width="584" height="432" alt="image" src="https://github.com/user-attachments/assets/e922a9f7-e789-4e16-a3a0-feb89dd5548d" />

Рекурсия с reduce:

<img width="706" height="149" alt="image" src="https://github.com/user-attachments/assets/1b47b47f-7698-4c29-a2cb-077b0ca807f4" />

Итеративный подход (без рекурсии, через стек):

<img width="616" height="476" alt="image" src="https://github.com/user-attachments/assets/7bb9048c-76e9-4c7f-9ec5-550064524fb2" />

`unshift` используется для сохранения исходного порядка, но он может быть медленным для больших массивов. Можно использовать `push`, а в конце развернуть результат.
<img width="980" height="407" alt="image" src="https://github.com/user-attachments/assets/5658a8ee-f017-4ce7-886d-0f36690fd0ad" />

