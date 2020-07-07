Pada kesempatan kali ini, saya akan menampilkan dokumentasi cara membuat aplikasi buku alamat menggunakan angular dan codeigniter. Program yang akan dibuat ini adalah Program Login yang memuat username/email, password, dengan  framework CodeIgniter. Dengan Sekenario user akan dapat masuk jika username password ada di tabel user dan akan diredirect ke halaman Home, jika salah tetap di halaman login dan akan muncul peringatan (warning). 

### Membuat Form Login CodeIgniter

Pertama adalah memastikan versi php diatas 7.2 jika tidak maka CodeIgniter tidak bisa dijalankan seperti dibawah ini,

<br>

 ![image](https://user-images.githubusercontent.com/62319865/86702789-7bc0ea80-c03d-11ea-80bf-c87a871f759e.png)

<br>
Coba gunakan perintah php -v untuk memastikan versi sekaligus mengecek apakah php sudah berjalan untuk environment tersebut, jika sudah maka akan muncul seperti ini <br><br>

![image](https://user-images.githubusercontent.com/62319865/86702859-8b403380-c03d-11ea-96c3-fbed95c4171a.png)

<br>
Jika belum maka akan muncul seperti ini, <br> 

![image](https://user-images.githubusercontent.com/62319865/86705187-d3f8ec00-c03f-11ea-919a-ac1c60a7a308.png)

<br>
Solusinya adalah menambahkan php ke environment dan jika versi php kurang maka bisa diupgrade namun jika kurang bisa mengupgrate dapat menginstal ulang xampp dengan versi yang lebih baru. Cara untuk memasukkan php ke environment komputer kita ialah sebagai berikut:
Pertama buka setting kemudian ke bagian system dan klik advanced system setting di sebelah kiri <br> 

![image](https://user-images.githubusercontent.com/62319865/86702912-985d2280-c03d-11ea-8afb-a9069b69ee7f.png)

<br>
kemudian akan muncul jendela seperti dibawah lalu klik environment Variables <br> 

![image](https://user-images.githubusercontent.com/62319865/86702933-9e530380-c03d-11ea-9ab0-866dfcb7808c.png)

<br>
klik path pada system variales, kemudian klik edit <br> 

![image](https://user-images.githubusercontent.com/62319865/86702953-a1e68a80-c03d-11ea-92cc-977e8a87c79d.png)

<br>
kemudian klik new dan klik browse, setelah itu cari letak file php yang dituju selanjutnya klik ok<br> 

![image](https://user-images.githubusercontent.com/62319865/86702969-a612a800-c03d-11ea-8aa8-c92ed4eb564e.png)

<br>
jika sudah mulai Kembali cmdnya dan ulang perintahnya, 
nah Kembali lagi ke topik utama, untuk menjalankan framework CodeIgniter maka gunakaan perintah php spark serve dan jangan lupa untuk mengaktifkan xampp<br> 

![image](https://user-images.githubusercontent.com/62319865/86702989-a9a62f00-c03d-11ea-923c-e5ca9f3ad50a.png)

<br>
dan tampilah awal frame akan seperti ini, <br>

![image](https://user-images.githubusercontent.com/62319865/86703007-ad39b600-c03d-11ea-9cf8-ec88a31ba7cb.png)

<br>
Yang pertama dilakukan ialah membuat database dan menyambungkan koneksi database, data base yang dibuat memliki 4 row dengan id, nama, email dan pass (password) seperti dibawah <br>

 ![image](https://user-images.githubusercontent.com/62319865/86703028-b165d380-c03d-11ea-97ae-38e0b3358032.png)

<br>
Koneksi database dilakukan pada file **database.php** di folder config, <br>

![image](https://user-images.githubusercontent.com/62319865/86703048-b62a8780-c03d-11ea-8d7e-11d50d995073.png) 
 
<br>
Data yang diubah ialah hostname,username, dan database pada **public $default** maka akan jadi seperti:

```php
public $default = [
		'DSN'      => '',
		'hostname' => '127.0.0.1',
		'username' => 'root',
		'password' => '',
		'database' => 'dtuser',
		'DBDriver' => 'MySQLi',
		'DBPrefix' => '',
		'pConnect' => false,
		'DBDebug'  => (ENVIRONMENT !== 'production'),
		'cacheOn'  => false,
		'cacheDir' => '',
		'charset'  => 'utf8',
		'DBCollat' => 'utf8_general_ci',
		'swapPre'  => '',
		'encrypt'  => false,
		'compress' => false,
		'strictOn' => false,
		'failover' => [],
		'port'     => 3306,
	];
```
\
Kemudian membuat model, yang diberi nama **user_model.php** , kodenya terlihat seperti berikut,

```php
<?php namespace App\Models;

use CodeIgniter\Model;

class UserModel extends Model
{
    public function getData($email, $password)
    {
        return $this->db->table('user')
        ->where(array('email'=>$email,'pass'=>$password))
        ->get()->getRowArray();
    }
}
```

Kemudian dapat melanjutkan dengan membuat controller  dan view untuk menampilkan form. Tampilan form akan dibuat dengan menggunakan bootstrap. File ini saya beri nama **user_form.php** dan untuk memperoleh kode bootstrapnya coba akses https://getbootstrap.com/ <br>  

![image](https://user-images.githubusercontent.com/62319865/86703097-bf1b5900-c03d-11ea-9ba8-1ae00a0752fa.png)

<br>

kode yang akan dipakai starter pack dan form, staterpack ada di https://getbootstrap.com/docs/4.5/getting-started/introduction/ pilih seperti gambar dibawah, 

<br> 

![image](https://user-images.githubusercontent.com/62319865/86703115-c3e00d00-c03d-11ea-93a0-e88eb6659d8a.png)

<br>

dan kode form yang akan digunakan diambil dari, https://getbootstrap.com/docs/4.5/components/forms/ dan pilih yang seperti dibawah, 

<br> 

![image](https://user-images.githubusercontent.com/62319865/86703130-c6dafd80-c03d-11ea-8374-c965cbaf3968.png)

<br>
dalam praktiknya kita akan menepelkan kode form pada starter pack boostrap yang sebelumnya telah dibungkus dengan class container, row dan col untuk membuatnya lebih terorganisir dan lebih rapi kemudian atur tata letaknya dan ganti yang perlu diganti seperti nama untuk input email dan password, keseluruhan kodenya akan terlihat seperti berikut, 

```php
<!doctype html>
<html lang="en">
  <head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

    <!-- Bootstrap CSS -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

    <title>Login</title>
  </head>
  <body>
      <div class="container">
          <div class="row">
              <div class="col-md-4 mx-auto pt-5">
              <form method="POST" action= "”>
                <div class="form-group">
                    <label for="email">Email address</label>
                    <input type="email" name ="email" class="form-control" id="email" aria-describedby="emailHelp">
                    <small id="emailHelp" class="form-text text-muted">We'll never share your email with anyone else.</small>
                </div>
                <div class="form-group">
                    <label for="password">Password</label>
                    <input type="password" name="password" class="form-control" id="password">
                </div>
                <div class="form-group form-check">
                    <input type="checkbox" class="form-check-input" id="exampleCheck1">
                    <label class="form-check-label" for="exampleCheck1">Check me out</label>
                </div>
                <button type="submit" class="btn btn-primary">Login</button>
                </form>
            </div>
          </div>
      </div>
  

    <!-- Optional JavaScript -->
    <!-- jQuery first, then Popper.js, then Bootstrap JS -->
    <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
  </body>
</html>
```

Kode `col-md-4 mx-auto pt-5` memiliki arti dalam tampilan seperti, <br>
Form biasa, <br>

![image](https://user-images.githubusercontent.com/62319865/86703160-cf333880-c03d-11ea-88bc-806f25008b4d.png)

 <br>

Kode `col-md-4` terlihat, 
<br>  

![image](https://user-images.githubusercontent.com/62319865/86703172-d2c6bf80-c03d-11ea-9330-1f66a1c8cfe5.png)

<br>

Kode `col-md-4 mx-auto` terlihat, 

<br>

![image](https://user-images.githubusercontent.com/62319865/86703185-d5c1b000-c03d-11ea-8acf-5c701fbeef49.png)

  <br>

Kode `col-md-4 mx-auto pt-5` terlihat, <br>

 ![image](https://user-images.githubusercontent.com/62319865/86703199-d9edcd80-c03d-11ea-9091-4ccbb2e0befe.png)
<br>

>Note: Tentu saja hasilnya belum bisa dilihat karena controller belum dibuat>

<br>
Kemudian lanjut dengan membuat controller untuk menampilkan form yang telah dibuat, filenya saya beri nama **login.php**, dan kodenya akan seperti, 

```php
<?php namespace App\Controllers;
use CodeIgniter\Controller;
use App\Models\UserModel;

class login extends BaseController{
    
    public function index()
    {
        return view('user_form');
    } 
}
```

Kemudian mengaplikasikan alogaritma _"jika password dan email sama dengan yang ada di database maka akan dapat akses masuk jika tidak akan tetap berada di halaman login"_ . 

Maka langkah pertama ialah membuat halaman ketika lolos dari form login, dengan nama **user_view.php** . Seperti diatas kita akan menggukan bootstrap. Kali ini menggunkan jumbotron untuk menjadi halaman sambutan bagi yang berhasil login, maka silahkan akses, https://getbootstrap.com/docs/4.5/components/jumbotron/  untuk melihat kodenya  dan jangan lupa untuk menggunakan bootstrap starter pack dulu, <br>
 
![image](https://user-images.githubusercontent.com/62319865/86703229-e114db80-c03d-11ea-8375-61b46608dcbe.png)

<br>
Maka kodenya akan seperti, 

```php
<!doctype html>
<html lang="en">
  <head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

    <!-- Bootstrap CSS -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

    <title>Wellcome!!</title>
  </head>
  <body>
    
<div class="jumbotron">
  <h1 class="display-4">Hello, World</h1>
  <p class="lead">This is a simple hero unit, a simple jumbotron-style component for calling extra attention to featured content or information.</p>
  <hr class="my-4">
  <p>It uses utility classes for typography and spacing to space content out within the larger container.</p>
  <a class="btn btn-primary btn-lg" href="#" role="button">Logout</a>
</div>

    <!-- Optional JavaScript -->
    <!-- jQuery first, then Popper.js, then Bootstrap JS -->
    <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
  </body>
</html>
```

Untuk controller **user_view.php** akan diberi nama **user.php** . Selanjutnya kodneya akan seperti,

```php
<?php namespace App\Controllers;

class User extends BaseController
{
    public function index()
    {
        return view('user_view');
    }
}
```

Kemudian membuat Function pada **login.php**, function ini berfungsi menerapkan logikanya dan diberi nama **login_action**, kodenya sebagai berikut,

```php
public function login_action()
    {
        $userm = new UserModel();
        
        $email=$this->request->getPost('email');
        $password=$this->request->getPost('password');

        $cek = $userm->getData($email, $password);

        if(($cek['email']==$email)&&($cek['pass']==$password))
        {
            session()->set('email',$cek['email']);
            session()->set('nama',$cek['nama']);
            session()->set('id',$cek['id']);
            return redirect()-> to(base_url('user'));
        }else{
            return redirect()->to(base_url('login'));
        }
    }
```

>note : penyebutan tanda ini [‘…..’] untuk pemanggilan kolom pada database jadi jangan lupa untuk menyesuaikan dengan database anda>
<br>

Kemudian edit  action dibagian form pada **user_form.php**. seperti berikut 

```php
.
.
.

<div class="container">
          <div class="row">
              <div class="col-md-4 mx-auto pt-5">
              <form method="POST"action="<?=base_url('login/login_action');?>">
                <div class="form-group">
                    <label for="email">Email address</label>
.
.
.
```

Maka sekarang jika pengguna login dengan email dan password yang benar dapat masuk ke halaman berikut, <br>

![image](https://user-images.githubusercontent.com/62319865/86703265-e96d1680-c03d-11ea-8dd9-115c6bbb1491.png)
 
<br>

Sekarang program telah berjalan namun belum ada pemberitahuan jika tidak dapat masuk karena salah  password ataupun usernamenya.  Maka dari itu kita akan buat alert dibagian form login. yang akan kita ubah ada di file controller login.php dan view di user_view.php. pertama kita ubah di function **login_action()** bagian **login.php** ditambahkan kode `session()->setFlashdata('gagal', 'Username/password salah');` Sehingga terlihat seperti,

```php
public function login_action()
    {
        $userm = new UserModel();
        
        $email=$this->request->getPost('email');
        $password=$this->request->getPost('password');

        $cek = $userm->getData($email, $password);

        if(($cek['email']==$email)&&($cek['pass']==$password))
        {
            session()->set('email',$cek['email']);
            session()->set('nama',$cek['nama']);
            session()->set('id',$cek['id']);
            return redirect()-> to(base_url('user'));
        }else{
            session()->setFlashdata('gagal', 'Username/password salah');
            return redirect()->to(base_url('login'));
        }
    }
```

Kemudian menambahakan pada **user_form.php**, kode berikut:

```php
.
.
</form>
                <p>
                    <?php if (!empty(session()->getFlashdata('gagal'))){?>
                        <div class="alert alert-warning">
                            <?php echo session()->getFlashData('gagal')?>
                        </div>
                    <?php } ?>
                </p>
            </div>
.
.
```

Maka jika terjadi kesalahan pada  login akan muncul seperti, <br>

![image](https://user-images.githubusercontent.com/62319865/86703321-f7bb3280-c03d-11ea-8716-272462901f8d.png)
 
<br>

Kemudian kita akan menambahkan pemanggilan nama untuk mengganti kata world pada halaman penyambutan, dengan menambahakan kode `<?= session()->get('nama');?>` pada **user_view.php**, maka akan menghasilkan kode seperti berikut:

```php
.
.
<div class="jumbotron">
  <h1 class="display-4">Hello, <?= session()->get('nama');?>!</h1>
  <p class="lead">This is a simple hero unit, a simple jumbotron-style component for calling extra attention to featured content or information.</p>
  <hr class="my-4">
  <p>It uses utility classes for typography and spacing to space content out within the larger container.</p>
.
.
```

Dan hasilnya akan seperti ini, <br>

![image](https://user-images.githubusercontent.com/62319865/86703337-fb4eb980-c03d-11ea-9746-3e765a8dae14.png)

 <br>

Sekarang akan kita buat fitur logout untuk menggeluarkan dari halaman user dan kembali ke bagian login dengan mengganti tombol Learn More menjadi Logout dan menambahkan function pada **login.php** sebagai berikut, 

```php
    public function logout()
    {
        session()-> destroy();
        return redirect()->to(base_url('login'));
    }
```

Kemudian kita tambahkan pada **user_view.php** kode sebagai berikut,

```php
.
.
 <a class="btn btn-primary btn-lg" href="<?= base_url('login/logout');?>" role="button">Logout</a>
</div>
.
.
```

Maka akan tampil seperti berikut, <br>

![image](https://user-images.githubusercontent.com/62319865/86703361-00136d80-c03e-11ea-87ca-68b06f1e8a3b.png)

 <br>

Dalam kasus ini, program sudah bisa tersambung ke database, hanya yang memasukkan email dan password dengan benar saja yang bisa masuk, terdapat pemanggilan nama yang telah berhasil login dan fitur logout sudah berjalan 
