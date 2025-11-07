

## 🗳️ Laravel Online Voting System

A simple Laravel-based online voting application where:

* Public users can **vote once** for a candidate using their email.
* Admins can **manage candidates** (create, edit, delete, view votes).
* Secure login for both **admin** and **voter** users.

---





## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone //
cd online-voting-system
```

### 2️⃣ Install Dependencies

```bash
composer install
npm install
npm run dev
```

### 3️⃣ Set Up Environment

Copy the `.env` file and update your database details:

```bash
cp .env.example .env
```

Then generate the app key:

```bash
php artisan key:generate
```

### 4️⃣ Run Migrations

```bash
php artisan migrate
```

If you have seeders for default admin:

```bash
php artisan db:seed
```

### 5️⃣ Start the Server

```bash
php artisan serve
```

---



## 🔑 Default Admin Credentials (if seeded)

```
Username: admin
Password: 12345
```


---

## 🧩 Middleware Used

| Middleware | Description                                |
| ---------- | ------------------------------------------ |
| `admin`    | Protects admin routes                      |
| `voter`    | Ensures voter session exists before voting |

---



## 🧑‍💻 Contributing

Pull requests are welcome!
If you’d like to improve the design, add features, or fix bugs, please fork the repo and submit a PR.

---

## 🪪 License

This project is open-source under the [MIT License](LICENSE).

---




