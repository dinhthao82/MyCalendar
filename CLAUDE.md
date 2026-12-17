# Project: MyCalendar

App di động (Android/iOS) giúp phụ huynh có con đi học: quét/nhập thời khóa biểu, nhắc giờ đi học, chuẩn bị đồ dùng theo môn, nhắc soạn cặp tối hôm trước, lập lịch học bài buổi tối. Hỗ trợ nhiều bé.

## Stack
React Native (Expo, managed workflow) + TypeScript, Expo Router, `expo-sqlite` (lưu cục bộ), `expo-notifications` (nhắc cục bộ), TanStack Query (chỉ khi có gọi API), Jest + React Native Testing Library.

Giai đoạn MVP chạy hoàn toàn cục bộ, chưa cần server.

## Lệnh
- Dev: `npx expo start`
- Android: `npx expo run:android`
- iOS: `npx expo run:ios`
- Test: `npm test -- --watchAll=false`
- Lint: `npm run lint`
- Typecheck: `npx tsc --noEmit`

## Quy ước
- Function component + hooks, không dùng class component.
- Mỗi component một thư mục: `Button/Button.tsx`, `Button.test.tsx`, `index.ts`.
- Không dùng `any`; props luôn có type rõ ràng.
- Logic dùng lại được tách thành custom hook trong `src/hooks/`.
- Truy cập dữ liệu (SQLite, API) qua `src/data/` hoặc `src/api/`, không gọi trực tiếp trong component.
- Màn hình nằm trong `app/` (Expo Router); component dùng chung nằm trong `src/components/`.
- Style bằng `StyleSheet.create`, không viết style inline phức tạp.
- Truy cập được (a11y): đặt `accessibilityLabel` và `accessibilityRole` cho nút và input, vùng bấm tối thiểu 44x44, test theo role/text.
- Thông báo (notification) và báo thức đặt qua một module riêng `src/notifications/`; không rải rác trong màn hình.

## Mô hình dữ liệu (MVP)
- **Child**: bé (biệt danh, khối lớp, màu hiển thị).
- **Subject**: môn học, kèm danh sách đồ cần mang mặc định (sửa được).
- **TimetableEntry**: thứ, tiết, giờ bắt đầu/kết thúc, môn, thuộc bé nào.
- **ChecklistItem**: đồ dùng cho một môn hoặc một ngày, có thể sửa riêng từng ngày.
- Thiết kế hỗ trợ nhiều bé ngay từ đầu; thời khóa biểu cho phép ngoại lệ theo ngày (nghỉ lễ, đổi tiết) và tuần chẵn/lẻ.

## Quyền riêng tư
- Chỉ lưu biệt danh và khối lớp của bé, không lưu ảnh mặt hay thông tin định danh.
- Không đưa API key vào app; mọi lệnh gọi model (quét thời khóa biểu bằng ảnh) đi qua backend.

## Phạm vi MVP
Nhập thời khóa biểu thủ công, nhiều bé, checklist đồ dùng theo môn (sửa được), nhắc soạn cặp buổi tối. Báo thức giờ đi học, quét ảnh, chia sẻ gia đình và lịch học tối để các giai đoạn sau.

## Definition of Done
Typecheck, lint và test đều pass; có test cho code mới; chạy thử được trên Expo Go hoặc máy ảo khi có thay đổi giao diện.
