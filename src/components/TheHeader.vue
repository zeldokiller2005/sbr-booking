<template>
  <header class="header">
    <div class="logo">СБР</div>
    <nav class="nav">
      <a href="#" class="nav-link">Главная</a>
      <a href="#" class="nav-link">Ресурсы</a>
      <a href="#" class="nav-link">Где нас найти?</a>
      <button class="login-btn">Войти</button>
    </nav>
  </header>
</template>

<style scoped>
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 40px;
  background-color: #fff;
  box-shadow: 0 2px 10px rgba(0,0,0,0.05);
}
.logo {
  font-weight: bold;
  font-size: 22px;
  color: #365E58; /* Цвет из вашего макета */
}
.nav {
  display: flex;
  gap: 25px;
  align-items: center;
}
.nav-link {
  text-decoration: none;
  color: #333;
  font-size: 14px;
  transition: color 0.3s;
}
.nav-link:hover {
  color: #365E58;
}
.login-btn {
  background: #365E58;
  color: white;
  border: none;
  padding: 8px 20px;
  border-radius: 30px;
  cursor: pointer;
  font-size: 14px;
}
.login-btn:hover {
  opacity: 0.9;
}
</style>