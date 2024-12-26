Welcome to the ProjectTest_FE wiki!

Các thông tin liên quan:

Version sử dụng: Angular v19.0.0.1

****Thư viện sử dụng: ****
* Angular Material
* Angular CLI

****Các component chính:****
* _Quản lý container_: 
   1. container
   2. detail-container 
* _Quản lý phiếu nhập_
   1. phieu-nhap-container
   2. detail-phieu-nhap
   3. add-phieu-nhap
* _Quản lý phiếu xuất_
   1. phieu-xuat-container
   2. detail-phieu-xuat
   3. add-phieu-xuat

****Luồng đi của component****
login-in
main-app
        > sidenav (dùng để lưu button chọn chuyển component)
        > body    (để chứa các giao diện chuyển)
              > container > detail-container
              > phieu-nhap-container
                                    > detail-phieu-nhap
                                    > add-phieu-nhap
              > phieu-xuat-container
                                    > detail-phieu-xuat
                                    > add-phieu-xuat

****Thông tin các Thư mục tạo ra trong app****
_componentThuVien_: chứa các component chính và phụ của app.
_key_: dùng để lưu các mã tên dùng để trả giá trị và loại table trả giá trị ngang.
_model_: lưu các class khai báo để gán kiểu dữ liệu.
_service_: 
  * Class ApiService: lưu các class khai báo kết nối API.
  * Class DataService: khai báo các biến dùng chuyền dữ liệu đi giữa các component.

