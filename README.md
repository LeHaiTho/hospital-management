# HỆ THỐNG QUẢN LÝ BỆNH VIỆN - API DOCUMENTATION

## TỔNG QUAN HỆ THỐNG

Hệ thống quản lý đặt lịch khám bệnh trực tuyến với các tính năng:

- Đặt lịch khám bệnh online
- Quản lý bệnh viện, bác sĩ, chuyên khoa
- Chatbot tư vấn y tế
- Thanh toán trực tuyến
- Thông báo và nhắc nhở

## KIẾN TRÚC HỆ THỐNG

```
┌─────────────────────────────────────────────────────────────────────┐
│                           FRONT-END                                 │
├─────────────────────────────┬───────────────────────────────────────┤
│          Web Client         │          Mobile App                   │
│                             │                                       │
│         React.js            │       React Native                    │
│         Vite                │       Expo                            │
│         Redux Toolkit       │       Redux Toolkit                   │
│         Ant Design          │       React Native Paper             │
│         Styled Components   │       React Navigation               │
│         React Router        │       Expo Notifications             │
│         Chart.js            │       Socket.io Client                │
│         Socket.io Client    │       Firebase Auth                   │
│                             │       Google Sign-In                  │
└─────────────────────────────┴───────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────┐
│                           API GATEWAY                               │
│                         Express.js Server                          │
│                                                                     │
│  • JWT Authentication      • Socket.io Real-time                   │
│  • CORS Configuration      • File Upload (Multer)                  │
│  • Rate Limiting           • Security (Helmet)                     │
│  • Request Validation      • Logging (Morgan)                      │
└─────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         BACKEND SERVICES                           │
│                         Node.js + Express.js                       │
│                                                                     │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐    │
│  │   Controllers   │  │   Middlewares   │  │    Services     │    │
│  │                 │  │                 │  │                 │    │
│  │ • Auth          │  │ • JWT Verify    │  │ • OpenAI API    │    │
│  │ • Appointments  │  │ • Role Check    │  │ • ZaloPay       │    │
│  │ • Hospitals     │  │ • Input Valid   │  │ • MoMo          │    │
│  │ • Doctors       │  │ • File Upload   │  │ • Firebase      │    │
│  │ • Specialties   │  │ • Error Handle  │  │ • NodeMailer    │    │
│  │ • ChatBot AI    │  │ • Rate Limit    │  │ • Socket.io     │    │
│  │ • Payments      │  │ • CORS          │  │ • Cron Jobs     │    │
│  │ • Notifications │  │ • Security      │  │ • SMS Service   │    │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      DATABASE & STORAGE                            │
│                                                                     │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐    │
│  │   PostgreSQL    │  │   File Storage  │  │   External APIs │    │
│  │                 │  │                 │  │                 │    │
│  │ • Sequelize ORM │  │ • Local Uploads │  │ • OpenAI GPT-4  │    │
│  │ • Database      │  │ • Images        │  │ • ZaloPay API   │    │
│  │ • Relationships │  │ • Documents     │  │ • MoMo API      │    │
│  │ • Transactions  │  │ • Medical Files │  │ • Firebase      │    │
│  │ • Migrations    │  │ • QR Codes      │  │ • Google Maps   │    │
│  │ • Indexes       │  │ • Barcodes      │  │ • SMS Gateway   │    │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

## CÔNG NGHỆ SỬ DỤNG

### 🎯 Frontend Technologies

#### **Web Application (Client)**

- **Framework**: React.js 18.3.1
- **Build Tool**: Vite 5.3.4
- **State Management**: Redux Toolkit + React Redux
- **UI Framework**: Ant Design 5.21.3
- **Styling**: Styled Components 6.1.13
- **Routing**: React Router DOM 6.25.1
- **Charts**: Chart.js + React Chart.js 2
- **Calendar**: React Big Calendar, FullCalendar
- **PDF Generation**: jsPDF + jsPDF AutoTable
- **Real-time**: Socket.io Client
- **HTTP Client**: Axios
- **Authentication**: JWT Decode
- **Date Handling**: Moment.js, Day.js, Date-fns

#### **Mobile Application**

- **Framework**: React Native 0.74.5
- **Platform**: Expo 51.0.39
- **State Management**: Redux Toolkit + React Redux
- **UI Framework**: React Native Paper 5.12.5
- **Navigation**: React Navigation 6.1.18
- **Authentication**:
  - Firebase Auth 19.0.0
  - Google Sign-In 13.1.0
- **Push Notifications**: Expo Notifications 0.28.19
- **Real-time**: Socket.io Client 4.8.1
- **Camera**: Expo Camera, Expo Image Picker
- **Location**: Expo Location
- **Barcode**: Expo Barcode Scanner, React Native Barcode Builder
- **Calendar**: React Native Calendars, React Native Big Calendar
- **Storage**: Async Storage
- **HTTP Client**: Axios

### ⚙️ Backend Technologies

#### **Server Framework**

- **Runtime**: Node.js
- **Framework**: Express.js 4.19.2
- **Language**: JavaScript (CommonJS)
- **Process Manager**: Nodemon (development)

#### **Database & ORM**

- **Database**: PostgreSQL
- **ORM**: Sequelize 6.37.3
- **Migrations**: Sequelize CLI
- **Connection**: pg (node-postgres)

#### **Authentication & Security**

- **JWT**: jsonwebtoken 9.0.2
- **Password Hashing**: bcrypt 5.1.1, bcryptjs 2.4.3
- **Security Headers**: Helmet 7.1.0
- **CORS**: cors 2.8.5
- **Input Validation**: validator 13.12.0

#### **AI & Machine Learning**

- **AI API**: OpenAI GPT-4 (openai 4.77.0)
- **Natural Language**: natural 8.0.1
- **Text Processing**: Custom keyword matching algorithms

#### **Payment Integration**

- **ZaloPay**: Custom integration with callback handling
- **MoMo**: Payment gateway integration
- **Crypto**: crypto-js 4.2.0 for secure transactions

#### **Communication & Notifications**

- **Real-time**: Socket.io 4.8.1
- **Email**: Nodemailer 6.9.15
- **SMS**: Vonage Server SDK 3.19.2
- **Push Notifications**: Firebase Admin 12.4.0

#### **File & Media Handling**

- **File Upload**: Multer 1.4.5-lts.1
- **File System**: fs-extra 11.2.0
- **Path Handling**: Node.js built-in path module

#### **Utilities & Tools**

- **Environment**: dotenv 16.4.5
- **Logging**: Morgan 1.10.0
- **Scheduling**: node-cron 3.0.3
- **Date/Time**: Moment.js 2.30.1
- **UUID**: uuid 10.0.0
- **Slugify**: slugify 1.6.6

#### **Development Tools**

- **Auto-restart**: nodemon 3.1.4
- **Database CLI**: sequelize-cli 6.6.2
- **HTTP Parser**: body-parser 1.20.2

### 🔗 External Services & APIs

#### **AI & Analytics**

- **OpenAI GPT-4**: Medical consultation chatbot
- **Natural Language Processing**: Symptom analysis

#### **Payment Gateways**

- **ZaloPay**: Vietnamese payment platform
- **MoMo**: Vietnamese e-wallet

#### **Cloud Services**

- **Firebase**: Authentication & push notifications
- **Google Services**: Maps, Sign-In

#### **Communication**

- **Email Service**: SMTP via Nodemailer
- **SMS Service**: Vonage (formerly Nexmo)

### 📱 Platform Support

#### **Web Browsers**

- Chrome, Firefox, Safari, Edge
- Responsive design for mobile browsers

#### **Mobile Platforms**

- **iOS**: iPhone, iPad (via Expo)
- **Android**: Phones, tablets (via Expo)
- **Development**: Expo Go for testing

### 🛠️ Development Environment

#### **Version Control**

- **Git**: Distributed version control
- **Repository Structure**: Monorepo with separate client/server/mobile

#### **Package Managers**

- **npm**: Node.js package management
- **npm scripts**: Automated build and deployment

#### **Code Quality**

- **ESLint**: JavaScript/React linting (client)
- **Prettier**: Code formatting (implied by Vite setup)

## CHI TIẾT CÁC CONTROLLER

### 1. authController: Xử lý chức năng xác thực người dùng

- **login()**: Nhận thông tin đăng nhập (username, password), xác thực tài khoản, kiểm tra trạng thái kích hoạt, trả về JWT token
- **changePasswordFirstLogin()**: Xử lý đổi mật khẩu lần đầu đăng nhập, kiểm tra độ mạnh mật khẩu, kích hoạt tài khoản
- **getUserInfoWithToken()**: Lấy thông tin người dùng dựa trên JWT token
- **registerPatient()**: Tạo tài khoản bệnh nhân mới với role customer
- **registerNewPatient()**: Đăng ký tài khoản bệnh nhân mới và tự động đăng nhập
- **registerStaff()**: Tạo tài khoản nhân viên cho bệnh viện
- **googleSignIn()**: Xử lý đăng nhập bằng Google OAuth

### 2. userController: Quản lý thông tin người dùng

- **createAccount()**: Tạo tài khoản mới cho các role khác nhau (doctor), gửi email thông báo
- **createProfile()**: Tạo hồ sơ bệnh nhân cho bản thân hoặc thành viên gia đình
- **getAllProfileOfUser()**: Lấy tất cả hồ sơ của người dùng (bản thân + thành viên gia đình)
- **getInfoDoctor()**: Lấy thông tin bác sĩ từ user_id
- **getInfoUser()**: Lấy thông tin chi tiết của user theo ID
- **createUserAccount()**: Tạo tài khoản user mới
- **updateUserProfile()**: Cập nhật thông tin cá nhân người dùng
- **updateFamilyMember()**: Cập nhật thông tin thành viên gia đình
- **getUsers()**: Lấy danh sách tất cả người dùng (admin)
- **getUserById()**: Lấy thông tin user theo ID
- **createUser()**: Tạo người dùng mới
- **lockUser()**: Khóa/mở khóa tài khoản người dùng
- **updateUser()**: Cập nhật thông tin người dùng

### 3. doctorController: Quản lý thông tin bác sĩ

- **createDoctor()**: Tạo tài khoản bác sĩ mới, thêm vào bệnh viện, gán chuyên khoa
- **updateDoctor()**: Cập nhật thông tin bác sĩ (thông tin cá nhân, chuyên khoa, phí khám)
- **getAllDoctor()**: Lấy danh sách tất cả bác sĩ với thông tin chi tiết
- **filterDoctor()**: Lọc bác sĩ theo chuyên khoa, bệnh viện, khu vực
- **getDoctorOfHospital()**: Lấy danh sách bác sĩ của một bệnh viện cụ thể
- **getAllDoctorAdmin()**: Lấy danh sách bác sĩ cho admin quản lý
- **getDoctorNameList()**: Lấy danh sách tên bác sĩ (dropdown)
- **getDoctorDetail()**: Lấy thông tin chi tiết bác sĩ, đánh giá, chuyên khoa
- **getDoctorById()**: Lấy thông tin bác sĩ theo ID
- **getDoctorByLicenseCode()**: Tìm bác sĩ theo mã chứng chỉ hành nghề
- **getAllDoctorOnline()**: Lấy danh sách bác sĩ đang online

### 4. hospitalController: Quản lý bệnh viện

- **createHospital()**: Tạo bệnh viện mới và tài khoản quản lý, gửi email thông báo
- **getListHospital()**: Lấy danh sách tất cả bệnh viện
- **getListHospitalForMobile()**: Lấy danh sách bệnh viện cho mobile app
- **deleteHospital()**: Xóa bệnh viện
- **getHospitalById()**: Lấy thông tin bệnh viện theo ID hoặc của manager hiện tại
- **updateHospital()**: Cập nhật thông tin bệnh viện (tên, địa chỉ, hình ảnh, tọa độ)
- **getHospital_shiftTyes()**: Lấy ca làm việc của bệnh viện
- **getHospitalNearBy()**: Tìm bệnh viện gần vị trí người dùng
- **getHospitalDetail()**: Lấy thông tin chi tiết bệnh viện với chuyên khoa, bác sĩ
- **getHospitalConditions()**: Lấy điều kiện tìm kiếm bệnh viện (tỉnh thành, chuyên khoa)
- **disableHospital()**: Vô hiệu hóa bệnh viện

### 5. appointmentController: Quản lý cuộc hẹn khám bệnh

- **createAppointment()**: Tạo lịch hẹn mới, xử lý thanh toán, tạo thông báo
- **getAppointmentsByUserId()**: Lấy danh sách lịch hẹn của người dùng với bộ lọc
- **getAppointmentsByDoctorId()**: Lấy lịch hẹn của bác sĩ theo ngày
- **getHistoryBookingOfHospital()**: Lấy lịch sử đặt lịch của bệnh viện
- **getAppointmentById()**: Lấy chi tiết lịch hẹn theo ID
- **getAppointmentByIdByHospital()**: Lấy thông tin lịch hẹn cho bệnh viện
- **getAppointmentCompletedById()**: Lấy lịch hẹn đã hoàn thành
- **getAllAppointmentsByHospitalId()**: Lấy tất cả lịch hẹn của bệnh viện
- **updateAppointmentStatusAfterPayment()**: Cập nhật trạng thái sau thanh toán
- **updateAppointmentStatusById()**: Cập nhật trạng thái lịch hẹn
- **getAppointmentSoon()**: Lấy lịch hẹn sắp tới
- **getAppointmentNeedChange()**: Lấy lịch hẹn cần thay đổi
- **suggestAppointment()**: Gợi ý lịch hẹn thay thế
- **changeAppointment()**: Thay đổi lịch hẹn
- **cancelAppointment()**: Hủy lịch hẹn
- **deleteFamilyMember()**: Xóa thành viên gia đình
- **updatePaymentStatus()**: Cập nhật trạng thái thanh toán

### 6. specialtyController: Quản lý chuyên khoa

- **addSpecialty()**: Thêm chuyên khoa mới, tự động tạo từ khóa bằng AI
- **updateSpecialty()**: Cập nhật thông tin chuyên khoa, cập nhật từ khóa
- **deleteSpecialty()**: Xóa chuyên khoa
- **getListSpecialty()**: Lấy danh sách tất cả chuyên khoa
- **getListSpecialtyOnlyIdAndName()**: Lấy danh sách ID và tên chuyên khoa
- **getSpecialtyIdFilterList()**: Lấy danh sách chuyên khoa để lọc với thông tin bác sĩ
- **getSpecialtyByHospitalId()**: Lấy chuyên khoa theo bệnh viện
- **getSpecialtyDetailOfHospital()**: Lấy chi tiết chuyên khoa của bệnh viện
- **generateKeywordsForSpecialty()**: Tạo từ khóa cho chuyên khoa bằng OpenAI

### 7. hospitalSpecialtyController: Quản lý dịch vụ chuyên khoa bệnh viện

- **addHospitalSpecialty()**: Thêm/cập nhật dịch vụ chuyên khoa cho bệnh viện
- **updateHospitalSpecialty()**: Cập nhật thông tin dịch vụ chuyên khoa
- **softDeleteHospitalSpecialty()**: Xóa mềm dịch vụ chuyên khoa
- **addSpecialtyToHospital()**: Thêm nhiều chuyên khoa vào bệnh viện
- **getListHospitalSpecialties()**: Lấy danh sách dịch vụ chuyên khoa của bệnh viện
- **getListSpecialtyOfHospital()**: Lấy danh sách chuyên khoa có trong bệnh viện
- **getHospitalBySpecialtyAndDoctorId()**: Tìm bệnh viện theo chuyên khoa và bác sĩ

### 8. doctorScheduleController: Quản lý lịch làm việc bác sĩ

- **createDoctorSchedule()**: Tạo lịch làm việc cho bác sĩ, chia slot thời gian
- **getDoctorScheduleDates()**: Lấy danh sách ngày có lịch của bác sĩ
- **getAppointmentSlotsByDoctorAndDate()**: Lấy slot thời gian khả dụng theo ngày
- **getDoctorSchedule()**: Lấy lịch làm việc của bác sĩ hiện tại
- **getDoctorScheduleAfterCurrentDate()**: Lấy lịch từ ngày hiện tại trở đi
- **getDoctorWorkplace()**: Lấy nơi làm việc của bác sĩ
- **getDoctorScheduleBySpecialtyAndHospital()**: Lấy lịch bác sĩ theo chuyên khoa và bệnh viện
- **createDoctorSchedule2()**: Tạo lịch làm việc phiên bản 2
- **getAllDoctorSchedule()**: Lấy tất cả lịch làm việc
- **getDoctorAllSchedules()**: Lấy toàn bộ lịch của bác sĩ

### 9. detailedExamResultController: Quản lý kết quả khám chi tiết

- **createDetailedExamResult()**: Tạo kết quả khám chi tiết, lưu đơn thuốc, kết quả xét nghiệm
- **getDetailedExamResultByAppointmentCode()**: Lấy kết quả khám theo mã lịch hẹn
- **getDoctorDetailedExamResults()**: Lấy danh sách kết quả khám của bác sĩ
- **getPatientExamHistory()**: Lấy lịch sử khám bệnh của bệnh nhân

### 10. paymentController: Xử lý thanh toán

- **createPayment()**: Tạo giao dịch thanh toán qua ZaloPay
- **callback()**: Xử lý callback từ cổng thanh toán, xác thực MAC

### 11. notificationController: Quản lý thông báo

- **createNotification()**: Tạo thông báo mới và gửi push notification
- **createNewAppointmentNotification()**: Tạo thông báo lịch hẹn mới
- **createAppointmentReminder()**: Tạo thông báo nhắc nhở lịch hẹn
- **getNotifications()**: Lấy danh sách thông báo của người dùng
- **markNotificationAsRead()**: Đánh dấu thông báo đã đọc
- **markAllNotificationAsRead()**: Đánh dấu tất cả thông báo đã đọc

### 13. doctorUnavailableTimeController: Quản lý thời gian nghỉ của bác sĩ

- **createDoctorUnavailableTime()**: Tạo đơn xin nghỉ của bác sĩ
- **appointmentByDoctorUnavailableTime()**: Lấy lịch hẹn bị ảnh hưởng khi bác sĩ nghỉ
- **getDoctorUnavailableTimeList()**: Lấy danh sách đơn nghỉ của bác sĩ
- **getDoctorUnavailableTimeListByHospital()**: Lấy danh sách đơn nghỉ theo bệnh viện
- **updateDoctorUnavailableTimeStatus()**: Duyệt/từ chối đơn nghỉ, tự động tìm bác sĩ thay thế

### 14. chatBotController: Chatbot tư vấn y tế

- **chat()**: Xử lý câu hỏi của người dùng, phân tích triệu chứng, gợi ý chuyên khoa và bệnh viện phù hợp bằng OpenAI API
- **refreshKeywords()**: Cập nhật từ khóa chuyên khoa sử dụng AI

### 15. Các controller khác:

- **workingDayController**: Quản lý ngày làm việc
- **ratingController**: Quản lý đánh giá bác sĩ
- **searchController**: Tìm kiếm thông tin
- **questionController**: Quản lý câu hỏi
- **messageController**: Quản lý tin nhắn chat
- **pushTokenController**: Quản lý token push notification
- **uploadController**: Xử lý upload file
- **roleController**: Quản lý vai trò người dùng

## PHÂN TÍCH CHI TIẾT LOGIC CHATBOT AI

### 1. HỆ THỐNG QUẢN LÝ TỪ KHÓA CHUYÊN KHOA (chatBotController.js)

#### 1.1. Cấu hình và khởi tạo:

```javascript
const { OpenAI } = require("openai");
const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});
```

- **Dòng 1**: Import thư viện OpenAI để sử dụng GPT API
- **Dòng 2-4**: Khởi tạo client OpenAI với API key từ biến môi trường
- **Mục đích**: Thiết lập kết nối với OpenAI GPT-4 để xử lý câu hỏi y tế

#### 1.2. Quản lý file từ khóa:

```javascript
const keywordsFilePath = path.join(__dirname, "../data/specialtyKeywords.json");

const loadKeywords = () => {
  try {
    if (fs.existsSync(keywordsFilePath)) {
      const data = fs.readFileSync(keywordsFilePath, "utf8");
      return JSON.parse(data);
    }
    return {};
  } catch (error) {
    console.error("Lỗi khi đọc file từ khóa:", error);
    return {};
  }
};
```

- **Dòng 1**: Định nghĩa đường dẫn file lưu từ khóa JSON
- **Dòng 3-5**: Kiểm tra file tồn tại, đọc nội dung và parse JSON
- **Dòng 6**: Trả về object rỗng nếu file không tồn tại
- **Dòng 7-10**: Xử lý lỗi và trả về object rỗng
- **Mục đích**: Đọc dữ liệu từ khóa đã lưu để sử dụng cho việc phân tích triệu chứng

#### 1.3. Lưu từ khóa vào file:

```javascript
const saveKeywords = (keywords) => {
  try {
    const dir = path.dirname(keywordsFilePath);
    if (!fs.existsSync(dir)) {
      fs.mkdirSync(dir, { recursive: true });
    }
    fs.writeFileSync(
      keywordsFilePath,
      JSON.stringify(keywords, null, 2),
      "utf8"
    );
  } catch (error) {
    console.error("Lỗi khi lưu file từ khóa:", error);
  }
};
```

- **Dòng 3**: Lấy đường dẫn thư mục chứa file
- **Dòng 4-6**: Tạo thư mục nếu chưa tồn tại (recursive: true tạo cả thư mục cha)
- **Dòng 7-11**: Ghi dữ liệu JSON vào file với format đẹp (indent 2 spaces)
- **Mục đích**: Lưu trữ từ khóa mới được tạo bởi AI vào file để tái sử dụng

#### 1.4. Tạo từ khóa tự động bằng OpenAI:

```javascript
const generateKeywordsForSpecialty = async (specialty) => {
  try {
    const prompt = `Hãy liệt kê 10 triệu chứng hoặc từ khóa phổ biến liên quan đến chuyên khoa y tế "${
      specialty.name
    }". 
    Mô tả chuyên khoa: "${specialty.description || ""}".
    Chỉ trả về danh sách các từ khóa, mỗi từ khóa trên một dòng, không đánh số.`;

    const completion = await openai.chat.completions.create({
      messages: [
        { role: "user", content: prompt },
        {
          role: "system",
          content:
            "Bạn là một trợ lý y tế chuyên nghiệp. Hãy liệt kê các triệu chứng và từ khóa y tế chính xác.",
        },
      ],
      model: "gpt-4o-mini",
    });

    const response = completion.choices[0].message.content;
    const keywords = response
      .split("\n")
      .map((keyword) => keyword.trim())
      .filter((keyword) => keyword && !keyword.match(/^\d+\./));

    return keywords;
  } catch (error) {
    console.error(
      `Lỗi khi tạo từ khóa cho chuyên khoa ${specialty.name}:`,
      error
    );
    return [];
  }
};
```

- **Dòng 3-6**: Tạo prompt cho OpenAI với tên và mô tả chuyên khoa
- **Dòng 8-18**: Gọi OpenAI API với:
  - **role: "user"**: Câu hỏi từ người dùng
  - **role: "system"**: Hướng dẫn AI đóng vai trò trợ lý y tế
  - **model: "gpt-4o-mini"**: Sử dụng mô hình GPT-4 mini (tiết kiệm chi phí)
- **Dòng 20**: Lấy nội dung phản hồi từ AI
- **Dòng 21-24**: Xử lý kết quả:
  - **split("\n")**: Tách từng dòng
  - **map(trim())**: Loại bỏ khoảng trắng đầu cuối
  - **filter()**: Loại bỏ dòng trống và dòng có số thứ tự
- **Mục đích**: Tự động tạo danh sách từ khóa triệu chứng cho mỗi chuyên khoa

### 2. HÀM CHAT CHÍNH - LOGIC PHÂN TÍCH (chatBotController.js)

#### 2.1. Tiền xử lý input:

```javascript
const chat = async (req, res) => {
  try {
    const { question } = req.body;

    if (!question) {
      return res.status(400).json({ message: "Vui lòng nhập câu hỏi" });
    }

    const normalizedQuestion = question.toLowerCase();
```

- **Dòng 3**: Lấy câu hỏi từ request body
- **Dòng 5-7**: Validation kiểm tra câu hỏi có tồn tại
- **Dòng 9**: Chuẩn hóa câu hỏi thành chữ thường để so sánh dễ dàng

#### 2.2. Lấy danh sách chuyên khoa:

```javascript
const specialties = await Specialty.findAll({
  attributes: ["id", "name", "description"],
});
```

- **Mục đích**: Lấy tất cả chuyên khoa từ database để so khớp với câu hỏi

#### 2.3. Logic phân tích triệu chứng:

```javascript
let matchedSpecialty = null;
let matchedKeywords = [];

for (const [specialtyName, keywords] of Object.entries(specialtyKeywords)) {
  const foundKeywords = keywords.filter((keyword) =>
    normalizedQuestion.includes(keyword.toLowerCase())
  );

  if (foundKeywords.length > 0) {
    const specialty = specialties.find(
      (s) =>
        s.name.toLowerCase().includes(specialtyName.toLowerCase()) ||
        specialtyName.toLowerCase().includes(s.name.toLowerCase())
    );

    if (specialty) {
      matchedSpecialty = specialty;
      matchedKeywords = foundKeywords;
      break;
    }
  }
}
```

- **Dòng 1-2**: Khởi tạo biến lưu chuyên khoa và từ khóa phù hợp
- **Dòng 4**: Duyệt qua tất cả chuyên khoa và từ khóa
- **Dòng 5-7**: Tìm từ khóa có trong câu hỏi:
  - **filter()**: Lọc từ khóa
  - **includes()**: Kiểm tra câu hỏi có chứa từ khóa
- **Dòng 9-17**: Nếu tìm thấy từ khóa:
  - Tìm chuyên khoa tương ứng trong database
  - So khớp tên chuyên khoa (cả 2 chiều)
  - Lưu kết quả và thoát vòng lặp

#### 2.4. Fallback tìm kiếm theo tên chuyên khoa:

```javascript
if (!matchedSpecialty) {
  for (const specialty of specialties) {
    if (normalizedQuestion.includes(specialty.name.toLowerCase())) {
      matchedSpecialty = specialty;
      matchedKeywords = [specialty.name];
      break;
    }
  }
}
```

- **Mục đích**: Nếu không tìm thấy từ từ khóa, thử tìm trực tiếp theo tên chuyên khoa

#### 2.5. Gọi OpenAI để tư vấn:

```javascript
const completion = await openai.chat.completions.create({
  messages: [
    { role: "user", content: question },
    {
      role: "system",
      content:
        "Bạn là một trợ lý chuyên tư vấn y tế, hãy trả lời ngắn gọn và hữu ích.",
    },
  ],
  model: "gpt-4o-mini",
});

const aiResponse = completion.choices[0].message.content;
```

- **Mục đích**: Luôn gọi AI để có câu trả lời chuyên nghiệp, không phụ thuộc vào việc tìm thấy chuyên khoa

#### 2.6. Tìm bệnh viện phù hợp:

```javascript
    if (matchedSpecialty) {
      const hospitalWithSpecialty = await Hospital.findOne({
        include: [
          {
            model: HospitalSpecialty,
            as: "hospitalSpecialty",
            where: {
              specialty_id: matchedSpecialty.id,
              consultation_fee: { [Op.gt]: 0 },
            },
          },
        ],
        order: [["createdAt", "DESC"]],
      });
```

- **Dòng 2-12**: Tìm bệnh viện có chuyên khoa phù hợp:
  - **include**: Join với bảng HospitalSpecialty
  - **consultation_fee > 0**: Chỉ lấy bệnh viện có phí khám (đang hoạt động)
  - **order by createdAt DESC**: Ưu tiên bệnh viện mới nhất

#### 2.7. Tạo phản hồi tổng hợp:

```javascript
if (hospitalWithSpecialty) {
  const response = {
    ai_response: `${aiResponse}\n\nDựa trên các triệu chứng như ${matchedKeywords.join(
      ", "
    )}, tôi nghĩ bạn nên tham khảo ý kiến bác sĩ chuyên khoa ${
      matchedSpecialty.name
    }. Tôi đã tìm được một bệnh viện phù hợp có thể giúp bạn.`,
    hospitals: hospitalWithSpecialty,
  };

  return res.status(200).json(response);
}
```

- **Mục đích**: Kết hợp câu trả lời AI + gợi ý chuyên khoa + thông tin bệnh viện

### 3. TÍCH HỢP AI VÀO QUẢN LÝ CHUYÊN KHOA (specialtyController.js)

#### 3.1. Tự động tạo từ khóa khi thêm chuyên khoa:

```javascript
const addSpecialty = async (req, res) => {
  // ... code tạo chuyên khoa ...

  try {
    const keywords = await generateKeywordsForAI(newSpecialty);
    if (keywords.length > 0) {
      const currentKeywords = loadKeywords();
      currentKeywords[newSpecialty.name] = keywords;
      saveKeywords(currentKeywords);
      console.log(`Đã tạo ${keywords.length} từ khóa cho chuyên khoa ${newSpecialty.name}`);
    }
  } catch (keywordError) {
    console.error("Lỗi khi tạo từ khóa tự động:", keywordError);
    // Không trả về lỗi, vẫn tiếp tục lưu chuyên khoa
  }
```

- **Mục đích**: Tự động tạo từ khóa cho chuyên khoa mới bằng AI
- **Logic**: Không fail nếu tạo từ khóa lỗi, vẫn lưu chuyên khoa thành công

#### 3.2. Cập nhật từ khóa khi sửa chuyên khoa:

```javascript
const updateSpecialty = async (req, res) => {
  // ... code validation và update ...

  if (name && name !== oldName) {
    try {
      const currentKeywords = loadKeywords();

      if (oldKeywords) {
        delete currentKeywords[oldName];
      }

      const keywords = await generateKeywordsForAI(updatedSpecialty);
      if (keywords.length > 0) {
        currentKeywords[updatedSpecialty.name] = keywords;
        saveKeywords(currentKeywords);
      }
    } catch (keywordError) {
      console.error("Lỗi khi cập nhật từ khóa:", keywordError);
    }
  }
```

- **Mục đích**: Khi đổi tên chuyên khoa, tự động cập nhật từ khóa
- **Logic**: Xóa từ khóa cũ, tạo từ khóa mới cho tên mới

#### 3.3. Xóa từ khóa khi xóa chuyên khoa:

```javascript
const deleteSpecialty = async (req, res) => {
  // ... code xóa chuyên khoa ...

  try {
    const currentKeywords = loadKeywords();
    if (currentKeywords[specialtyName]) {
      delete currentKeywords[specialtyName];
      saveKeywords(currentKeywords);
      console.log(`Đã xóa từ khóa của chuyên khoa ${specialtyName}`);
    }
  } catch (keywordError) {
    console.error("Lỗi khi xóa từ khóa:", keywordError);
  }
```

- **Mục đích**: Đồng bộ xóa từ khóa khi xóa chuyên khoa

### 4. LUỒNG HOẠT ĐỘNG TỔNG THỂ:

```
1. User đặt câu hỏi về triệu chứng
       ↓
2. Hệ thống chuẩn hóa câu hỏi (lowercase)
       ↓
3. So khớp với từ khóa đã lưu
       ↓ (nếu tìm thấy)
4. Xác định chuyên khoa phù hợp
       ↓
5. Tìm bệnh viện có chuyên khoa đó
       ↓
6. Gọi OpenAI tạo câu trả lời chuyên nghiệp
       ↓
7. Kết hợp: AI response + gợi ý chuyên khoa + bệnh viện
       ↓
8. Trả về cho user
```

### 5. ĐIỂM MẠNH CỦA THIẾT KẾ:

1. **Hybrid Intelligence**: Kết hợp rule-based (từ khóa) + AI (GPT)
2. **Fault Tolerance**: Luôn có câu trả lời dù không tìm thấy chuyên khoa
3. **Auto-scaling**: Tự động tạo từ khóa cho chuyên khoa mới
4. **Data Persistence**: Lưu từ khóa vào file để tái sử dụng
5. **Performance**: Tìm kiếm local trước, gọi AI sau
6. **Actionable Results**: Không chỉ tư vấn mà còn đưa ra gợi ý bệnh viện cụ thể

## TÍNH NĂNG NỔI BẬT

### 1. Chatbot AI Tư Vấn Y Tế

- Sử dụng OpenAI GPT-4 để tư vấn sức khỏe
- Phân tích triệu chứng và gợi ý chuyên khoa phù hợp
- Tự động tạo từ khóa cho chuyên khoa bằng AI
- Tìm kiếm bệnh viện có chuyên khoa phù hợp

### 2. Hệ Thống Đặt Lịch Thông Minh

- Đặt lịch online với nhiều phương thức thanh toán
- Tự động chia slot thời gian cho bác sĩ
- Gợi ý lịch thay thế khi có xung đột
- Thông báo và nhắc nhở tự động

### 3. Quản Lý Nghỉ Phép Bác Sĩ

- Đăng ký nghỉ phép online
- Tự động tìm bác sĩ thay thế
- Thông báo cho bệnh nhân khi có thay đổi

### 4. Thanh Toán Trực Tuyến

- Tích hợp ZaloPay, MoMo
- Xử lý callback bảo mật
- Cập nhật trạng thái tự động

### 5. Hệ Thống Thông Báo

- Push notification realtime
- Email tự động
- Nhắc nhở lịch hẹn
