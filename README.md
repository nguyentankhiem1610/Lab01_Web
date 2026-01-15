<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>BT2</title>
    <link
      rel="stylesheet"
      href="https://maxcdn.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css"
    />
    <link rel="stylesheet" href="styles.css" />
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.5.2/js/bootstrap.min.js"></script>
  </head>

  <body>
    <div class="row">
      <div class="col-12 bg-info">
        <div id="productCarousel" class="carousel slide" data-ride="carousel">
          <ul class="carousel-indicators">
            <li
              data-target="#productCarousel"
              data-slide-to="0"
              class="active"
            ></li>
            <li data-target="#productCarousel" data-slide-to="1"></li>
            <li data-target="#productCarousel" data-slide-to="2"></li>
          </ul>

          <div class="carousel-inner">
            <div class="carousel-item active">
              <img src="media/bg1.jpg" alt="bg1" />
            </div>

            <div class="carousel-item">
              <img src="media/bg2.jpg" alt="bg2" />
            </div>

            <div class="carousel-item">
              <img src="media/bg3.jpg" alt="bg3" />
            </div>
          </div>

          <a
            class="carousel-control-prev"
            href="#productCarousel"
            data-slide="prev"
          >
            <span class="carousel-control-prev-icon"></span>
          </a>

          <a
            class="carousel-control-next"
            href="#productCarousel"
            data-slide="next"
          >
            <span class="carousel-control-next-icon"></span>
          </a>
        </div>
      </div>
    </div>
    <div class="row">
      <div class="d-none d-md-inline col-md-3 col-12">
        <nav class="navbar navbar-expand-sm bg-light">
          <ul class="navbar-nav flex-column">
            <li class="nav-item">
              <a class="nav-link" href="#">Điện thoại</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#">Máy tính</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#">Thiết bị</a>
            </li>
          </ul>
        </nav>
      </div>
      <div class="col-9">
        <div class="content d-flex flex-wrap gap-3 p-3">
          <div class="card" style="width: 250px">
            <img
              src="media/dienthoai.png"
              alt="Điện thoại"
              class="card-img-top"
            />
            <div class="card-body">
              <h4 class="card-title">iPhone 17</h4>
              <p class="card-text">Giá chỉ 1đ hãy mua ngay</p>
              <div class="btncard">
                <a href="#" class="btn btn-primary">Xem thêm</a>
              </div>
            </div>
          </div>
          <div class="card" style="width: 250px">
            <img
              src="media/maytinh.webp"
              alt="Máy tính"
              class="card-img-top"
            />
            <div class="card-body">
              <h4 class="card-title">Laptop Gaming</h4>
              <p class="card-text">Hiệu năng mạnh, giá sinh viên</p>
              <div class="btncard">
                <a href="#" class="btn btn-primary">Xem thêm</a>
              </div>
            </div>
          </div>
          <div class="card" style="width: 250px">
            <img
              src="media/thietbi.jpeg"
              alt="Thiết bị"
              class="card-img-top"
            />
            <div class="card-body">
              <h4 class="card-title">Phụ kiện công nghệ</h4>
              <p class="card-text">Chuột, bàn phím, tai nghe</p>
              <div class="btncard">
                <a href="#" class="btn btn-primary">Xem thêm</a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="row bg-primary text-white">
      <div class="col-12 p-3">
        <h5>Thông tin liên hệ</h5>
        <h6>Số điện thoại: 1900 10 0 biết</h6>
        <h6>Email: trangbaitap@tapcode.com</h6>
      </div>
    </div>
  </body>
</html>




