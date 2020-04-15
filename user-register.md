# User Register

## endpoint
    /user/register

## method
    POST

## form data
* email : email dari user
* fullname : nama lengkap dari user
* username : username dari user
* password : password untuk akun user

## success response
```
{
    status: 200,
    user: {
        id: 1,
        fullname: "Isnanda Muhammad Zain",
        email: "isndmz@gmail.com",
        role: "admin",
        username: "isnanda_admin",
    }
}
```