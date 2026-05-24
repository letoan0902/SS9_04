# Phan tich su khac biet cau hinh giua moi truong Dev va Prod

## 1. Muc dich cua tung moi truong

### Moi truong Dev (Development)
- Muc dich chinh la de lap trinh vien debug va theo doi luong xu ly cua ung dung trong qua trinh phat trien.
- Can thay log ngay lap tuc tren man hinh console cua IDE.
- Can thay ca nhung log chi tiet nhat (muc DEBUG) de phat hien loi logic, kiem tra gia tri bien, theo doi flow request.
- Khong can luu log ra file vi moi lan chay lai ung dung la mot phien lam viec moi.
- Hieu nang ghi log khong phai la uu tien hang dau.

### Moi truong Prod (Production)
- Muc dich chinh la giam sat suc khoe he thong, truy vet su co, va phuc vu audit khi can.
- KHONG in log ra console vi khong co ai ngoi doc console tren server.
- Phai luu log ra file de co the xem lai bat cu luc nao.
- Chi ghi tu muc INFO tro len (INFO, WARN, ERROR) de giam khoi luong log, tranh ghi nhung thong tin debug khong can thiet lam day o cung.
- Bat buoc phai co co che cat file (rotation) va nen file cu de dam bao log khong chiem het dung luong o cung server.

## 2. So sanh chi tiet

| Tieu chi              | Dev                     | Prod                              |
|-----------------------|-------------------------|-----------------------------------|
| Noi xuat log          | Console (man hinh)      | File (app.log)                    |
| Muc log toi thieu     | DEBUG                   | INFO                              |
| Appender su dung      | ConsoleAppender         | RollingFileAppender               |
| Rotation (cat file)   | Khong can               | Cat khi file vuot 10MB            |
| Luu tru log cu        | Khong can               | Giu toi da 30 ngay                |
| Nen file log cu       | Khong can               | Co (dinh dang .gz)                |
| Muc do chi tiet       | Cao (xem tat ca debug)  | Vua du (chi thong tin van hanh)   |

## 3. Tai sao can tach cau hinh theo Profile

- Neu dung chung mot cau hinh cho ca Dev va Prod se gap van de:
  + Neu de muc DEBUG tren Prod: file log se phat sinh rat nhanh, chiem het o cung, anh huong hieu nang.
  + Neu de muc INFO tren Dev: lap trinh vien mat di nhung thong tin debug quan trong, kho tim loi.
  + Neu ghi ra file tren Dev: bat tien, phai mo file rieng de xem thay vi doc truc tiep tren console IDE.
  + Neu chi ghi ra console tren Prod: tat ung dung la mat het log, khong the truy vet su co.

- Spring Boot ho tro co che Profile (spring.profiles.active) ket hop voi the <springProfile> trong logback-spring.xml, cho phep dinh nghia cau hinh log rieng biet cho tung moi truong trong cung mot file cau hinh duy nhat.

## 4. Giai phap

- Su dung file logback-spring.xml voi 2 khoi <springProfile>:
  + Profile "dev": Cau hinh ConsoleAppender, root level = DEBUG.
  + Profile "prod": Cau hinh RollingFileAppender voi SizeAndTimeBasedRollingPolicy, gioi han 10MB/file, giu 30 ngay, root level = INFO.
