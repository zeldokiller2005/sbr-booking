<template>
  <section class="team-section">
    <h2 class="section-title">Наша команда</h2>
    <div class="team-grid">
      <!-- Карточка 1 -->
      <div class="team-card">
        <img src="https://randomuser.me/api/portraits/women/1.jpg" alt="Сотрудник" class="avatar" />
        <h4>Елена Смирнова</h4>
        <span class="role">Менеджер проекта</span>
        <span class="email">e.smirnova@company.com</span>
      </div>
      <!-- Карточка 2 -->
      <div class="team-card">
        <img src="https://randomuser.me/api/portraits/men/2.jpg" alt="Сотрудник" class="avatar" />
        <h4>Иван Петров</h4>
        <span class="role">HR-специалист</span>
        <span class="email">i.petrov@company.com</span>
      </div>
      <!-- Карточка 3 -->
      <div class="team-card">
        <img src="https://randomuser.me/api/portraits/women/3.jpg" alt="Сотрудник" class="avatar" />
        <h4>Анна Иванова</h4>
        <span class="role">Разработчик</span>
        <span class="email">a.ivanova@company.com</span>
      </div>
      <!-- Карточка 4 -->
      <div class="team-card">
        <img src="https://randomuser.me/api/portraits/men/4.jpg" alt="Сотрудник" class="avatar" />
        <h4>Дмитрий Сидоров</h4>
        <span class="role">Аналитик</span>
        <span class="email">d.sidorov@company.com</span>
      </div>
    </div>
  </section>
</template>

<style scoped>
.team-section {
  max-width: 1200px;
  margin: 0 auto;
  padding: 50px 20px;
}
.section-title {
  text-align: center;
  font-size: 28px;
  margin-bottom: 30px;
  color: #333;
}
.team-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
}
.team-card {
  background: white;
  padding: 20px;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
  transition: transform 0.2s;
}
.team-card:hover {
  transform: translateY(-5px);
}
.avatar {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  object-fit: cover;
  margin-bottom: 10px;
}
.team-card h4 {
  margin: 5px 0;
  font-size: 18px;
}
.role {
  color: #888;
  font-size: 14px;
  display: block;
  margin-bottom: 5px;
}
.email {
  color: #365E58;
  font-size: 13px;
  text-decoration: underline;
}
</style>