<script setup>
const handleSubmit = async (e) => {
  e.preventDefault();
  const form = document.forms.files;
  const formData = new FormData(form);

  try {
    const response = await fetch("http://127.0.0.1:5000/compare", {
      method: "POST",
      body: formData
    });

    if (!response.ok) {
      const error = await response.json();
      alert("Ошибка: " + error.error);
      return;
    }

    const blob = await response.blob();
    const link = document.createElement("a");
    link.href = URL.createObjectURL(blob);
    link.download = formData.get("name_final_name") + ".xlsx";
    document.body.appendChild(link);
    link.click();
    link.remove();
  } catch (err) {
    alert("Ошибка соединения: " + err.message);
  }
};
</script>

<template>
  <div class="forms">
    <form id="files" name="files" action="">
      <h2 style="text-align: center;">Автоматизация сравнения прайс-листов <br> ООО «ДионСофт»</h2>
      <div class="group import">
        <label for="imp_file">Шаблон для импорта .xlsx: </label>
        <input name="imp_file" type="file">
      </div>
      <div class="group all_services">
        <label for="all_services">Список всех услуг .xlsx:</label>
        <input name="all_services" type="file">
      </div>
      <div class="group file_1">
        <label for="st_imp_file">Название столбца, куда вставить коды(Шаблон для импорта):</label>
        <input name="st_imp_file" type="text" placeholder="Код">
      </div>
      <div class="group st_comparison_name_file_1">
        <label for="st_comparison_name_file_1">Название столбца для сравнения(Шаблон для импорта):</label>
        <input name="st_comparison_name_file_1" type="text" placeholder="Название в прайсе">
      </div>
      <div class="group st_all_services">
        <label for="st_all_services">Название столбца, откуда взять коды</label>
        <input name="st_all_services" type="text" placeholder="code">
      </div>
      <div class="group st_all_services_comparison">
        <label for="st_all_services_comparison">Название столбца для сравнения</label>
        <input name="st_all_services_comparison" type="text" placeholder="name">
      </div>
      <label for="name_final_name">Название итогового файла (без .xlsx):</label>
      <input name="name_final_name" type="text" placeholder="Готовый импорт">
      <button class="submit" @click="handleSubmit">Создать итоговый файл</button>
    </form>
  </div>
</template>

<style scoped>
.forms {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 2rem;
  min-height: 100vh;
  background: linear-gradient(135deg, #e4e6eb, #f0f2f5);
  font-family: 'Segoe UI', sans-serif;
}

form {
  backdrop-filter: blur(10px);
  background: rgba(255, 255, 255, 0.65);
  border-radius: 16px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
  padding: 2rem;
  width: 100%;
  max-width: 600px;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  transition: all 0.3s ease-in-out;
}

form h2 {
  font-size: 1.6rem;
  font-weight: 600;
  color: #2e2e2e;
  text-align: center;
}

.group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

label {
  font-weight: 500;
  color: #333;
}

input[type="text"],
input[type="file"] {
  padding: 0.75rem 1rem;
  border: 1px solid #d1d1d1;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.8);
  font-size: 1rem;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

input:focus {
  border-color: #0078d4;
  box-shadow: 0 0 0 2px rgba(0, 120, 212, 0.3);
  outline: none;
}

.submit {
  margin-top: 0.5rem;
  padding: 0.75rem;
  background: #0078d4;
  color: white;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease-in-out, transform 0.1s ease-in-out;
}

.submit:hover {
  background: #0063b1;
}

.submit:active {
  transform: scale(0.98);
}
</style>
