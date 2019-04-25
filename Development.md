## A. Setup
### 1. Source code: git
![](https://i.stack.imgur.com/cEJjT.png)

Git chia ra làm 2 repositories
- `upstream`: Source nơi code của cả team sẽ được tổng hợp
- `origin`: Source cá nhân, là fork của `upstream`, khi làm thì push code lên origin
- Trước khi bắt đầu công việc, phải cập nhật source code từ upstream trước
  ```bash
  git checkout master
  git pull upstream master
  git checkout -b feature/xxx
  ```
- Khi tạo pull request, sẽ compare giữa `origin` branch `feature/xxx` với `upstream` branch `master`

### 2. Application
```bash
ruby -v
#=> 2.6.1
bundle install
bin/rails db:create db:migrate db:seed --trace
bin/rails s
```

### 3. Test
```bash
RAILS_ENV=test bin/rails db:migrate
bundle exec rspec spec/
```

## B. Xác thực và phân quyền (authentication & authorization)
### 1. Authentication: devise gem
- Ngoài các module cơ bản, còn có thêm `invitable` và `confirmable`. 
- Sau khi tạo user, `devise` sẽ gửi email kích hoạt. 
- Trong môi trường development, application sử dụng `letter_opener` để mở email. Để thấy email thì có thể xem trong thư mục `tmp/letter_opener`

### 2. Authorization: role + [pundit gem](https://github.com/varvet/pundit)
- `role` chỉ là 1 attribute trong `User` model
- Dùng gem `pundit` để quyết định xem người đang login có được cho phép dùng action hay không.
  - `pundit` sử dụng các `Policy` trong thư mục `app/policies`
  - Dùng các method cùng tên với controller action để quy định xem có được cho phép hay không 
  - Đặt tên `Policy` theo tên model. Ví dụ policy cho `User` model thì sẽ là `UserPolicy`
  - Tên method cùng tên với controller action. Ví dụ `UsersController#show` sẽ tương ứng với `UserPolicy#show`
  - Policy method trả về `true` có nghĩa là cho phép thực hiện action 
- Kiểm tra quyền người dùng:
  - Tại các controller thông thường, gọi method `authorize` khi cần xác thực
  - Tại các controller của `/admin` namespace, hầu hết gem `administrate` đã làm hết rồi
  - Do authorization trong `/admin` namespace được làm tự động, nên khi viết `Policy` phải chú ý viết cả phân quyền cho `.admin?`
- Ví dụ:

```ruby
# app/policies/user_policy.rb
def show?
  current_user == model || current_user.admin?
end

def index?
  current_user.admin?
end
```

```ruby
# app/controllers/users_controller.rb
def index
  # Ở action này, ta không có object @user cụ thể nào cả, nên ta check bằng model User
  authorize User
  @users = User.all
end

def show
  @user = User.find params[:id]
  # Trường hợp này có object @user nên ta check bằng @user
  authorize @user
end
```

## C. Test
Application sử dụng [`RSpec`](https://relishapp.com/rspec/rspec-core/docs/) làm công cụ test chính. RSpec khá tương đồng với [Rails test](https://guides.rubyonrails.org/testing.html)  
Cú pháp giữa RSpec và Rails test cũng khác nhau không nhiều
- Rails test
  ```ruby
  assert(something_to_be_true)
  ```
- RSpec
  ```ruby
  expect(something).to be_truthy
  ```

Để chạy được rspec, chạy `bundle exec rspec #{folder or file}`
```bash
bundle exec rspec spec/
bundle exec rspec spec/features 
bundle exec rspec spec/models/user_spec.rb
```


Test chia làm 2 loại: unit test và integration test.

### 1. Unit test 
- Test các thành phần nhỏ nhất: method, attribute ...
- Thường là test 1 trường hợp đúng và 2 trường hợp sai
  - Test các trường hợp sai sao cho nó gần với TH đúng nhất, gọi là test ở biên ( kiểu test ở n là đúng, nhưng n+1 lại là sai -> n và n+1 thường là 2 giá trị dùng để test )
  - Chỉ cần test các method / attribute public. `protected` và `private` không nên test trừ TH quá cụ thể.
- Test được viết vào các folder tương ứng với trong thư mục `app`. Ví dụ `app/models/user.rb` -> `spec/models/user_spec.rb`. Lưu ý hậu tố `_spec.rb` phía cuối file 
- Cheatsheet có thể xem tại [`devhint.io`](https://devhints.io/rspec)

### 2. Integration test
- Thường dùng để test các thành phần mà người dùng tương tác, mục tiêu là đảm bảo cho cả hệ thống chạy đúng như kỳ vọng ( có nghĩa là hầu hết chỉ test các TH đúng, rất ít khi cần test các trường hợp kiểu dữ liệu do kẻ xấu làm ... )
- Thường thì test views, controllers nằm trong loại này.
- Hiện tại chỉ có test views ở `spec/features`
- Dùng `capybara` để test (là 1 tool hoạt động y hệt như testcafe nhưng viết hoàn toàn cú pháp là ruby)
- Cheatsheet có thể xem tại [`devhint.io`](https://devhints.io/capybara)

### 3. Các tool hỗ trợ
#### 3.1. [shoulda-matchers](http://matchers.shoulda.io/docs/v4.0.1/)
- Là tool hỗ trợ viết test cho nhiều TH cụ thể nhanh hơn
- Ví dụ: test validate model khá dài, nhưng với `shoulda-matchers` thì chỉ cần 1 dòng
- Đọc kỹ document để biết nó hỗ trợ mình trong TH nào để dùng cho đúng 
- `shoulda-matchers` không đúng hết trong mọi TH, vì gem chỉ đúng trong điều kiện tiêu chuẩn, còn trong app thực tế đôi khi cài các gem khác khiến cho shoulda-matchers sai, vì thế lúc dùng cần tỉnh táo
#### 3.2. guard
- Là tool tự động chạy lại các thành phần trong app khi có file thay đổi
- Chạy:
  ```sh
  bundle exec guard
  ```
- guard sẽ tự:
  - `bundle install` khi Gemfile thay đổi -> restart app
  - Restart app khi file trong `config/` thay đổi
  - Tự chạy file test tương ứng khi có thay đổi. Ví dụ thay đổi `app/models/user.rb` thì nó sẽ chạy lại RSpec cho `spec/models/user_spec.rb`

#### 3.3. `factory_bot`
- Là tool tạo dữ liệu cho việc test
- Cheatsheet có thể xem tại [`devhint.io`](https://devhints.io/factory_bot)
- Dùng: ví dụ với `spec/factories/users.rb`
  ```ruby
  create :user #=> Tạo ra 1 user, email sẽ tịnh tiến nên không bị trùng 
  create :user, :admin #=> Tạo user theo `trait :admin`
  create_list :user, 10 #=> Tạo 10 users
  ```

### 4. Một số đoạn code hỗ trợ
- `Warden`: khi cần test trên 1 user đã login
  - Ví dụ: `spec/features/admin/users/index_spec.rb`
  - Gồm
  ```ruby
  include Warden::Test::Helpers
  Warden.test_mode!
  # ...
  after(:each) do
    Warden.test_reset! # cái này để tránh test trước ảnh hưởng tới test sau 
  end
  # ...
  # Login user vào hệ thống.
  # - Object `user`: người sẽ được login vào 
  # - `scope: :user`: Cái này phụ thuộc vào `devise_for :user` chứ ko lquan đến role 
  login_as user, scope: user
  # Tương tự, có thể logout user, là logout theo scope như ở trên
  logout :user 
  ```

# D. Coding convention
Ngoài việc tự rèn luyện code cho đẹp, có thể sử dụng một số tool để hỗ trợ check các lỗi về convention. Trong project này có sử dụng tool tên là `rubocop`
```bash
bundle exec rubocop
```
Project sử dụng convention của `rubocop-github`, khá là dễ dùng. Ví dụ với lỗi như thế này
```
spec/features/admin/users/new_spec.rb:58:27: C: Style/HashSyntax: Use the new Ruby 1.9 hash syntax.
    fill_in "user_email", :with => "tangvinhduong99@gmail.com"
```
Chỉ cần sửa thành như dưới đây là sẽ pass.
```ruby
fill_in "user_email", with: "tangvinhduong99@gmail.com"
```

**`rubocop` có thể hỗ trợ tự động sửa lỗi ( một số lỗi khó quá thì mình phải tự làm ) bằng cách thêm `-a`**
```bash
bundle exec rubocop -a
```
Tuy nhiên, vì tool sẽ edit trực tiếp code, nên cần phải commit code cũ trước khi chạy, để trong trường hợp xảy ra lỗi không như ý còn có thể checkout về code cũ.