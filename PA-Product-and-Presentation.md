# PA: Product and Presentation

The iNeedHelp project provides its users with a Q&A platform that helps them answer their questions in a complete, clean, and easy to read way. Its users are able to find multiple questions and answers along with a variety of everyday and specific topics.

## A9: Product

This artifact includes:
- Installation and use instructions as well as access credentials
- Input validation and other types of assistance provided by the application (help, notifications, redirects)
- Accessibility and Usability checks
- HTML and CSS validation


### 1. Installation

Link to the release with the final version of the source code in the group's Git repository: https://git.fe.up.pt/lbaw/lbaw2122/lbaw2153

Docker command to start the image available at the group's GitLab Container Registry using the production database.  

```docker
docker run -it -p 8000:80 --name=lbaw2153 -e DB_DATABASE="lbaw2153" -e DB_SCHEMA="lbaw2153" -e DB_USERNAME="lbaw2153" -e DB_PASSWORD="mOzHjfaF" git.fe.up.pt:5050/lbaw/lbaw2122/lbaw2153
```

### 2. Usage

[Product URL](http://lbaw2153.lbaw.fe.up.pt)

#### 2.1. Administration Credentials

[Administration URL](http://lbaw2153.lbaw.fe.up.pt/admin/users)

| Username | Password |
| -------- | -------- |
| admin    | admin    |

#### 2.2. User Credentials


| Type          | Username  | Password |
| ------------- | --------- | -------- |
| basic account | inspectora  | 123123 |
| basic account | sanchovies  | 123123 |
| Moderator     | JDean72 | jd72olaola |


### 3. Application Help

User assistence is provided in various ways such as:
- Automaticaly redirecting to login page when performing an action that needs authentication as a visitor
- Notifications when creating comments or answers


![Figure 1.1 - App Help 1](https://git.fe.up.pt/lbaw/lbaw2122/lbaw2153/-/raw/main/img/pa-appHelp1.png)

- Labels and hints on textboxs, which help users fill them

![Figure 1.2 - App Help 2](https://git.fe.up.pt/lbaw/lbaw2122/lbaw2153/-/raw/main/img/pa-appHelp2.png)

### 4. Input Validation

Inputs are validated using HTML and PHP validators as shown in these examples

```html
<input
    name="username"
    type="text"
    minlength="3"
    value="{{ old('username') }}"
    class="form-control @error('email') is-invalid @enderror"
    placeholder="JDean72"
    required
>
```  

```php
protected function validator(array $data): Validator
{
    return Validator::make($data, [
        'username' => 'required|string|min:3|max:25|unique:users',
        'email' => 'required|string|email|max:320|unique:users',
        'password' => 'required|string|min:5|confirmed',
    ]);
}

protected function create(array $data): User
{
    return User::create([
        'username' => $data['username'],
        'email' => $data['email'],
        'password' => bcrypt($data['password']),
        'full_name' => $data['full_name'] ?? null,
    ]);
}
```


### 5. Check Accessibility and Usability

Accessibility: https://git.fe.up.pt/lbaw/lbaw2122/lbaw2153/-/blob/main/docs/acessibilidade.pdf 

Usability: https://git.fe.up.pt/lbaw/lbaw2122/lbaw2153/-/blob/main/docs/usabilidade.pdf  

### 6. HTML & CSS Validation
  
HTML: https://git.fe.up.pt/lbaw/lbaw2122/lbaw2153/-/blob/main/docs/validator_html.pdf
CSS: https://git.fe.up.pt/lbaw/lbaw2122/lbaw2153/-/blob/main/docs/validator_css.pdf

### 7. Revisions to the Project

- No main alterations were made to the project besides small changes on the database like feeding a more realistic population, or removing some constraints and keys to make laravel integration more efficient.

### 8. Implementation Details

#### 8.1. Libraries Used

- [Bootstrap](https://getbootstrap.com/): an open source toolkit for developing with HTML, CSS, and JS.
- [Laravel](https://laravel.com/): a PHP Framework For Web Artisans.

#### 8.2 User Stories

| US Identifier | Name    | Module | Priority                       | Team Members               | State  |
| ------------- | ------- | ------ | ------------------------------ | -------------------------- | ------ |
|  US01          | See Home Page | --- | High | **Fabio Huang**, Vasco Garcia   |  100%  |
|  US02          | See About Page | M03 | High | **Ivo Ribeiro**, Fabio Huang                |   100%  | 
|  US03          | See Contact Page | M03 | High | **Ivo Ribeiro**  ,Vasco Garcia           |   100%  | 
|  US04          | Browse/Read Without Sign-in | M02 | High | **Vasco Garcia**, Fabio Huang            |   100%  | 
|  US05          | Search by name | M02 | High | **Pedro Pacheco** , Vasco Garcia              |   100%  | 
|  US06          | Search by topic or tag | M02 | High | **Ivo Ribeiro** , Vasco Garcia                 |   100%  | 
|  US11          | Sign-in | M01 | High | **Fabio Huang** , Vasco Garcia                 |   100%  | 
|  US12          | Registration | M01 | High | **Fabio Huang** , Vasco Garcia                 |   100%  | 
|  US13          | OAuth API Sign-up | M01 | Low | -                 |   0%  | 
|  US14          | OAuth API Sign-in | M01 | Low | -                 |   0%  |
|  US21          | Change Password | M01 | High | -                 |   0%  | 
|  US22          | Logout | M01 | High | **Fabio Huang**                 |   100%  | 
|  US23          | Recover Password | M01 | Medium | **Fabio Huang**                 |   100%  |  
|  US24          | Delete Account | M01 | Medium | **Ivo Ribeiro**                 |   90%  | 
|  US25          | View Profile | M05 | Medium | **Pedro Pacheco** , Vasco Garcia                |   90%  | 
|  US26          | Edit Profile | M05 | Medium | **Pedro Pacheco** , Fabio Huang                |   100%  | 
|  US31          | Edit Questions | M04 | High | **Pedro Pacheco**                |   100%  | 
|  US32          | Edit Question Tags | M04 | High | **Pedro Pacheco**                |   100%  | 
|  US33          | Mark as duplicate | M04 | Medium | -                |   0%  | 
|  US34          | Edit Content | M04 | Medium | -                |   0%  | 
|  US35          | Lock Question | M04 | Low | -                |   0%  |
|  US41          | Edit Question | M02 | High | **Ivo Ribeiro** , Fabio Huang                |   100%  | 
|  US42          | Delete Question | M02 | High | **Ivo Ribeiro** , Vasco Garcia                |   100%  | 
|  US51          | Edit Question Tags | M02 | High | **Fabio Huang**              |   100%  | 
|  US52          | Mark Answer as Correct | M02 | High | **Vasco Garcia**               |   100%  |
|  US61          | Administrator Accounts | M04 | High | **Fabio Huang**               |   100%  |
|  US62          | Administer User Accounts (search, view, edit) | M04 | High | **Fabio Huang**, Ivo Ribeiro               |   100%  |
|  US63          | Block/Unblock User Accounts | M04 | High | **Fabio Huang**               |   100%  |
|  US64          | Delete User Account | M04 | High | **Fabio Huang**               |   100%  |
|  US65          | Manage Tags | M04 | High | -              |   0%  | 



---


## A10: Presentation

### 1. Product presentation
 
Our product gives its users a clean and easy way to ask and answer questions about everyday or specific topics they or others might have.

[Product URL](http://lbaw2153.lbaw.fe.up.pt)


### 2. Video presentation

[![preview](https://git.fe.up.pt/lbaw/lbaw2122/lbaw2153/-/raw/main/img/lbaw2153.png)](https://drive.google.com/file/d/1UqQPkckxjtsBgQBm5w39d06OBQK2sFYx/view?usp=sharing)



---


## Revision history

Changes made to the first submission:
1. No main alterations were made to the project besides small changes on the database like feeding a more realistic population, or removing some constraints and keys to make Laravel integration more efficient, also we did not developed the badges feature due to time constrains.

***

GROUP2153, 10/01/2022

* Fabio Huang, [up201806829@g.uporto.pt](mailto:up201806829@g.uporto.pt) 
* Ivo Ribeiro, [up201307718@g.uporto.pt](mailto:up201307718@g.uporto.pt) (Editor)
* Pedro Pacheco, [up201806824@g.uporto.pt](mailto:up201806824@g.uporto.pt)
* Vasco Garcia, [up201805255@g.uporto.pt](mailto:up201805255@g.uporto.pt)
