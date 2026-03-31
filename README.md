# BambangShop Publisher App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases and methods to access the databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a basic functionality that makes BambangShop work: ability to create, read, and delete `Product`s.
This repository already contains a functioning `Product` model, repository, service, and controllers that you can try right away.

As this is an Observer Design Pattern tutorial repository, you need to implement another feature: `Notification`.
This feature will notify creation, promotion, and deletion of a product, to external subscribers that are interested of a certain product type.
The subscribers are another Rocket instances, so the notification will be sent using HTTP POST request to each subscriber's `receive notification` address.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Publisher" folder.
This Postman collection also contains endpoints that you need to implement later on (the `Notification` feature).

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    APP_INSTANCE_ROOT_URL="http://localhost:8000"
    ```
    Here are the details of each environment variable:
    | variable              | type   | description                                                |
    |-----------------------|--------|------------------------------------------------------------|
    | APP_INSTANCE_ROOT_URL | string | URL address where this publisher instance can be accessed. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)

## Mandatory Checklists (Publisher)
-   [x] Clone https://gitlab.com/ichlaffterlalu/bambangshop to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [x] Commit: `Create Subscriber model struct.`
    -   [x] Commit: `Create Notification model struct.`
    -   [x] Commit: `Create Subscriber database and Subscriber repository struct skeleton.`
    -   [x] Commit: `Implement add function in Subscriber repository.`
    -   [x] Commit: `Implement list_all function in Subscriber repository.`
    -   [x] Commit: `Implement delete function in Subscriber repository.`
    -   [x] Write answers of your learning module's "Reflection Publisher-1" questions in this README.
-   **STAGE 2: Implement services and controllers**
    -   [x] Commit: `Create Notification service struct skeleton.`
    -   [x] Commit: `Implement subscribe function in Notification service.`
    -   [x] Commit: `Implement subscribe function in Notification controller.`
    -   [x] Commit: `Implement unsubscribe function in Notification service.`
    -   [x] Commit: `Implement unsubscribe function in Notification controller.`
    -   [x] Write answers of your learning module's "Reflection Publisher-2" questions in this README.
-   **STAGE 3: Implement notification mechanism**
    -   [x] Commit: `Implement update method in Subscriber model to send notification HTTP requests.`
    -   [x] Commit: `Implement notify function in Notification service to notify each Subscriber.`
    -   [x] Commit: `Implement publish function in Program service and Program controller.`
    -   [x] Commit: `Edit Product service methods to call notify after create/delete.`
    -   [x] Write answers of your learning module's "Reflection Publisher-3" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Publisher) Reflections

#### Reflection Publisher-1

Dalam kasus BambangShop saat ini, satu model struct saja sudah cukup tanpa memerlukan interface atau trait. Interface atau trait hanya diperlukan jika BambangShop memiliki beberapa tipe subscriber yang memiliki mekanisme notifikasi yang berbeda.  

DashMap lebih diharapkan dibanding Vec untuk BambangShop. Penggunaan DashMap dengan URL sebagai key memberikan kompleksitas O(1) untuk operasi pencarian dan penghapusan, menghindari kompleksitas O(n) yang akan diperlukan jika menggunakan Vec.

Dashmap masih dibutuhkan karena meskipun lazy_static mengimplementasikan pattern singleton untuk memastikan hanya ada satu instansi subscriber di aplikasi, Dashmap memberikan akses konkuren yang thread-safe kepada instansi tunggal tersebut.

#### Reflection Publisher-2

Pemisahan antara Model, Service, dan Repository diperlukan agar setiap komponen memiliki tanggung jawab yang jelas. Model fokus pada representasi data dan aturan domain inti, Service menangani alur business logic, sedangkan Repository menangani akses data. Dengan pemisahan ini, kode menjadi lebih mudah dites dan dikembangkan karena perubahan aturan bisnis tidak langsung mencampur detail database, dan sebaliknya.

Jika hanya menggunakan Model, maka setiap model seperti Program, Subscriber, dan Notification cenderung saling memuat terlalu banyak logika dan ketergantungan. Akibatnya, coupling meningkat, potensi circular dependency membesar, dan masing-masing model bisa berubah menjadi "god object" yang sulit dipahami. Dampaknya adalah kompleksitas per model naik, pengujian jadi lebih sulit, serta perubahan kecil pada fitur notifikasi berisiko memengaruhi banyak bagian kode sekaligus.

Postman sangat membantu dalam pengujian API karena memungkinkan pengiriman request, validasi respons, dan pengecekan error handling tanpa perlu frontend terlebih dahulu. Dalam pengerjaan saat ini, Postman berguna untuk menguji endpoint subscribe/unsubscribe secara cepat dan berulang setelah perubahan kode.

#### Reflection Publisher-3

Dalam kasus BambangShop ini, Observer Pattern yang digunakan adalah Push model. BambangShop secara aktif mengirimkan data notifikasi kepada setiap subscriber setelah terjadi event seperti pembuatan atau penghapusan produk. Subscriber tidak perlu melakukan request untuk mendapatkan informasi, mereka menerima push langsung dari publisher.

Jika kita beralih ke Pull model, keuntungannya terletak pada fleksibilitas karena setiap subscriber dapat menentukan data apa yang mereka butuhkan dan mengambil hanya yang relevan, mengurangi payload yang tidak perlu. Namun, Pull model akan meningkatkan kompleksitas dan latency karena setiap subscriber harus melakukan request tambahan setelah menerima event trigger. Dalam konteks tutorial ini, Pull model akan menambah kompleksitas kode, meningkatkan coupling ke penyimpanan data yang shared, dan menimbulkan risiko inkonsistensi data jika terjadi perubahan antara saat event terjadi dan saat subscriber fetch data.

Jika kita tidak menggunakan multi-threading dalam proses notifikasi, flow notifikasi akan menjadi sinkron dan blocking. Artinya, request handling di publisher harus menunggu sampai semua subscriber selesai diproses sebelum merespons, yang menyebabkan lamanya response time dan aplikasi terasa lebih lambat seiring bertambahnya jumlah subscriber. Seorang subscriber yang lambat dapat menunda subscriber lainnya, mengurangi throughput sistem, dan di bawah beban tinggi sistem menjadi kurang responsif dan kurang scalable meskipun implementasinya lebih sederhana.

