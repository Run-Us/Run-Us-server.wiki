### 결정사항

- POSTMAN의 웹소켓 기능 사용

- **웹소켓 테스트 시 CONNECT메세지를 먼저 전송**해서 CONNECTED응답을 받아야 이후 메세지를 전송할 수 있음.

![Screenshot 2024-09-09 at 3 59 03 PM](https://github.com/user-attachments/assets/5e6cd58a-fe6b-4792-8066-8d3a3ebc846c)

- 메세지의 마지막에는 NULL문자를 기입해야함. 포스트맨에 있는 null문자 사용

![Screenshot 2024-09-09 at 3 59 23 PM](https://github.com/user-attachments/assets/23071f1e-efe4-44e6-a1ed-f0dca9dc2968)

- **Body를 포함하는 경우 Content-length를 기입해야한다.**

![Screenshot 2024-09-09 at 4 00 55 PM](https://github.com/user-attachments/assets/92cf3c9f-282d-4d60-aa36-12f8ab7b580d)
