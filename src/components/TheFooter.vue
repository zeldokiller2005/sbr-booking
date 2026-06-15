<template>
  <footer class="footer">
    <div class="footer-content">
      <div class="footer-copy">
        &copy; 2026 СБР — Сервис бронирования ресурсов.
      </div>
      <div class="footer-links">
        <a href="#">Политика конфиденциальности</a>
        <a href="#">Оферта</a>
        <a href="#">Контакты</a>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: #2c3e50;
  color: white;
  padding: 30px 20px;
  margin-top: 40px;
}
.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
}
.footer-links {
  display: flex;
  gap: 20px;
}
.footer-links a {
  color: #b0c4de;
  text-decoration: none;
}
.footer-links a:hover {
  color: white;
}
</style>