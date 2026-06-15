<template>
  <section class="booking-section">
    <div class="booking-container">
      <!-- Левая колонка: Календарь -->
      <div class="calendar-block">
        <h3 class="block-title">Календарь бронирования</h3>
        <div class="calendar-grid">
          <div class="calendar-day-header">Пн</div>
          <div class="calendar-day-header">Вт</div>
          <div class="calendar-day-header">Ср</div>
          <div class="calendar-day-header">Чт</div>
          <div class="calendar-day-header">Пт</div>
          <div class="calendar-day-header">Сб</div>
          <div class="calendar-day-header">Вс</div>
          
          <div class="calendar-day disabled">1</div>
          <div class="calendar-day disabled">2</div>
          <div class="calendar-day">3</div>
          <div class="calendar-day">4</div>
          <div class="calendar-day available">5</div>
          <div class="calendar-day available">6</div>
          <div class="calendar-day">7</div>
          <div class="calendar-day">8</div>
          <div class="calendar-day">9</div>
          <div class="calendar-day available">10</div>
          <div class="calendar-day">11</div>
          <div class="calendar-day">12</div>
          <div class="calendar-day">13</div>
          <div class="calendar-day">14</div>
          <div class="calendar-day">15</div>
          <div class="calendar-day available">16</div>
          <div class="calendar-day">17</div>
          <div class="calendar-day">18</div>
          <div class="calendar-day">19</div>
          <div class="calendar-day">20</div>
          <div class="calendar-day">21</div>
          <div class="calendar-day">22</div>
          <div class="calendar-day available">23</div>
          <div class="calendar-day">24</div>
          <div class="calendar-day">25</div>
          <div class="calendar-day">26</div>
          <div class="calendar-day">27</div>
          <div class="calendar-day">28</div>
          <div class="calendar-day">29</div>
          <div class="calendar-day">30</div>
          <div class="calendar-day">31</div>
        </div>
      </div>

      <!-- Правая колонка: Контакты -->
      <div class="contacts-block">
        <h3 class="block-title">Свяжитесь с нами</h3>
        <div class="contact-item">
          <div class="icon">📞</div>
          <div>
            <h4>Телефон</h4>
            <p>+7 (123) 456-78-90</p>
          </div>
        </div>
        <div class="contact-item">
          <div class="icon">✉️</div>
          <div>
            <h4>Email</h4>
            <p>booking@sbr.ru</p>
          </div>
        </div>
        <div class="contact-item">
          <div class="icon">📍</div>
          <div>
            <h4>Адрес</h4>
            <p>ул. Ленина, д. 1, офис 401</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.booking-section {
  background-color: #f9f9f9;
  padding: 60px 20px;
}
.booking-container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
}
.block-title {
  font-size: 24px;
  margin-bottom: 20px;
  color: #333;
}

/* Стили для календаря */
.calendar-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 8px;
}
.calendar-day-header {
  font-weight: bold;
  color: #333;
  text-align: center;
  padding: 10px 0;
  font-size: 12px;
}
.calendar-day {
  background: white;
  padding: 15px 0;
  text-align: center;
  border-radius: 6px;
  box-shadow: 0 1px 4px rgba(0,0,0,0.05);
  cursor: pointer;
  transition: transform 0.2s;
}
.calendar-day:hover {
  transform: scale(1.05);
  border: 1px solid #365E58;
}
.calendar-day.disabled {
  opacity: 0.3;
  cursor: default;
}
.calendar-day.available {
  background-color: #e8f5e9;
  font-weight: bold;
}

/* Стили для контактов */
.contacts-block {
  display: flex;
  flex-direction: column;
  gap: 20px;
}
.contact-item {
  display: flex;
  align-items: center;
  gap: 15px;
  background: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.05);
}
.contact-item .icon {
  font-size: 24px;
  width: 40px;
  height: 40px;
  background: #eef2f5;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}
.contact-item h4 {
  margin: 0 0 5px 0;
}
.contact-item p {
  margin: 0;
  color: #555;
}
</style>