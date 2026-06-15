<template>
  <section class="hero">
    <div class="overlay">
      <h1>СБР <span class="light">— Сервис бронирования ресурсов</span></h1>
      <p>Оптимизируйте использование офисных пространств и оборудования</p>
      <div class="buttons">
        <button class="btn-primary">Главная</button>
        <button class="btn-secondary">Ресурсы</button>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  height: 400px;
  /* Вставьте сюда любую картинку офиса */
  background: url('https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&w=1200&q=80') center/cover no-repeat;
  display: flex;
  align-items: center;
  justify-content: center;
}
.overlay {
  background: rgba(0,0,0,0.6);
  padding: 40px;
  border-radius: 12px;
  color: white;
  text-align: center;
  max-width: 800px;
}
.light { font-weight: 300; }
.buttons { display: flex; gap: 15px; justify-content: center; margin-top: 20px; }
.btn-primary { background: #365E58; color: white; border: none; padding: 10px 25px; border-radius: 30px; cursor: pointer; font-size: 16px; }
.btn-secondary { background: white; color: #365E58; border: none; padding: 10px 25px; border-radius: 30px; cursor: pointer; font-size: 16px; }
</style>