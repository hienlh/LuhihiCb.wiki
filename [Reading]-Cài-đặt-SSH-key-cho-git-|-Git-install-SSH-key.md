# SSH là gì?
SSH(Secure Shell) là một giao thức mạng dùng để thiết lập kết nối mạng một cách bảo mật.<br />
Khi làm việc với git, ssh sẽ giúp ta trong 2 việc:<br />
1. Bảo mật các kết nối của mình với server.<br />
2. Không phải nhập mật khẩu mỗi lần push code.<br />

Trong Git, nếu bạn sử dụng giao thức HTTPS để truyền tải dữ liệu giữa server và client thì mỗi lần bạn pull hay push đều cần phải nhập lại email và mật khẩu GitHub, vì vậ để bảo mật và nhanh chóng mình khuyên các bạn nên dùng giao thức SSH.<br />

# Cơ chế làm việc
Bạn sẽ có 2 key: public key và private key. Bạn sẽ gửi public key của bạn cho github, private key thì không chia sẽ. Sau đó, mỗi lần bạn giao tiếp với git thì ssh-agent sẽ làm tất cả các công việc liên quan đến bảo mật, xác thực cho bạn, và bạn sẽ không phải nhập mật khẩu nữa.<br />
Để hiểu rõ hơn bạn đọc ở link [này](https://en.wikipedia.org/wiki/Secure_Shell)!

# Cài đặt SSH key
1. Chạy Terminal.
2. Nhập lệnh sau: `ssh–keygen –t rsa –b 4096 –C “email_cua_ban@gmail.com”`<br />
3. Enter để chọn đường dẫn mặc định
4. Nhập mật khẩu cho key của bạn<br />

**Lưu ý** mật khẩu khi bạn gõ vào nó sẽ không hiển thị mấy dấu ******* như bình thường, nhưng bạn cứ gõ xong rồi Enter thôi. Thêm nữa, bạn nên chọn một mật khẩu **ĐỦ MẠNH** cho mình, bạn có thể [xem thêm lý do tại đây](https://help.github.com/en/articles/working-with-ssh-key-passphrases)
* Sau khi nhập mật khẩu, bạn sẽ nhận được thông báo về việc mật khẩu đã lưu vào địa chỉ lúc nãy bạn chỉ định:
- Câu lệnh trên sẽ sinh ra một public key và một private key, private key thì tuyệt đối đừng chia sẻ, còn public key thì share nó với github.<br />
- Bạn sẽ thấy dòng chữ: Your public key has been saved in: + path. Theo path đó, mở file và copy public key.<br />
- Đăng nhập vào `GitHub -> Setting -> SSH and GPG keys -> Add new SSH key`.<br />
- Điền public key và nhấp okie, từ giờ bạn có thể dùng giao thức SSH được rồi.<br />

# Tham khảo
- [https://japandevblog.wordpress.com/2017/08/10/tao-ssh-key-va-su-dung-ssh-key-trong-git/](https://japandevblog.wordpress.com/2017/08/10/tao-ssh-key-va-su-dung-ssh-key-trong-git/)<br />
- [https://topdev.vn/blog/git-hoc-nghiem-tuc-mot-lan-phan-1/](https://topdev.vn/blog/git-hoc-nghiem-tuc-mot-lan-phan-1/?fbclid=IwAR1sd0lqIpwMfPoFHCiERhxVLHpdCKKCaqoe0DCrhLpLXUxHxt8KLpSeMpc)<br />
