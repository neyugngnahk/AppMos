Step 1: Dùng terminal install các thư viện dưới đây:

pip install pyinstaller
pip install requests
pip install psutil
pip install pywin32
pip install PyQt6

Step 2: Vào trang https://files.jrsoftware.org/is/6/ cài đặt bản innosetup-6.5.4.exe để đóng gói app

Step 3: Mở 2 terminal song song.
    terminal 1: trở vào đường dẫn ...\desktop-app và chạy câu lệnh sau: pyinstaller --name MOSExam --onefile --windowed app.py
    terminal 2: trỏ vào đường dẫn của inosetup vừa nãy cài đặt. Thường sẽ là  C:\Program Files (x86)\Inno Setup 6 sau đó chạy câu lệnh sau : .\ISCC.exe "F:\AI_pencil\Mos_TEST\mos-exam-demo\desktop-app\installer\setup-script.iss<*thay bằng đường dẫn đến file setup-script.iss của bạn*>"  (lưu ý: lệnh này phải chạy sau khi lệnh ở terminal 1 đã chạy xong)

Step 4: Sau khi chạy xong 2 lệnh trên sẽ có một file.exe được tạo ra tại đường dẫn desktop-app\installer\output. chạy file .exe này để cài app vào máy.

Step 5: chạy local web demo (file index.html), ấn nút "Bắt đầu Bài thi Demo" để mở app.