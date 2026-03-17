# Guía para manejar diferentes tipos de inputs con Selenium (Python)

Esta guía cubre cómo automatizar los **controles más comunes de formularios web** usando Selenium.

---

# Tipos de inputs más comunes

En HTML encontrarás:

- input text
- input password
- input email
- textarea
- select (dropdown)
- radio button
- checkbox
- file upload
- button
- date
- hidden (no interactuable directamente)

---

# 1. Input de texto

HTML:

```html
<input type="text" name="username">
```

Selenium:

```python
input_text = driver.find_element(By.NAME, "username")
input_text.send_keys("Admin")
```

Limpiar antes de escribir:

```python
input_text.clear()
input_text.send_keys("Nuevo valor")
```

---

# 2. Input tipo password

HTML:

```html
<input type="password" name="password">
```

Selenium:

```python
driver.find_element(By.NAME, "password").send_keys("admin123")
```

---

# 3. Textarea

HTML:

```html
<textarea name="message"></textarea>
```

Selenium:

```python
driver.find_element(By.NAME, "message").send_keys("Hola mundo")
```

---

# 4. Select (Dropdown)

HTML:

```html
<select id="country">
  <option value="mx">México</option>
  <option value="us">USA</option>
</select>
```

Selenium usa la clase `Select`:

```python
from selenium.webdriver.support.ui import Select

select = Select(driver.find_element(By.ID, "country"))

# Por texto visible
select.select_by_visible_text("México")

# Por value
select.select_by_value("mx")

# Por índice
select.select_by_index(0)
```

---

# 5. Radio Button

HTML:

```html
<input type="radio" name="gender" value="male">
<input type="radio" name="gender" value="female">
```

Selenium:

```python
driver.find_element(By.XPATH, "//input[@value='male']").click()
```

Validar si está seleccionado:

```python
radio = driver.find_element(By.XPATH, "//input[@value='male']")
print(radio.is_selected())
```

---

# 6. Checkbox

HTML:

```html
<input type="checkbox" name="terms">
```

Selenium:

```python
checkbox = driver.find_element(By.NAME, "terms")

# Marcar solo si no está marcado
if not checkbox.is_selected():
    checkbox.click()
```

---

# 7. Input tipo file (subir archivos)

HTML:

```html
<input type="file" name="fileUpload">
```

Selenium:

```python
driver.find_element(By.NAME, "fileUpload").send_keys("C:\\ruta\\archivo.txt")
```

⚠️ Importante:

- No se usa `.click()`
- Se envía directamente la ruta del archivo

---

# 8. Botones

HTML:

```html
<button type="submit">Enviar</button>
```

Selenium:

```python
driver.find_element(By.XPATH, "//button[text()='Enviar']").click()
```

También puedes usar:

```python
input_password.submit()
```

---

# 9. Input tipo date

HTML:

```html
<input type="date" name="birthdate">
```

Selenium:

```python
driver.find_element(By.NAME, "birthdate").send_keys("1990-01-01")
```

Formato:

```
YYYY-MM-DD
```

---

# 10. Inputs dinámicos (recomendado usar waits)

Cuando el elemento tarda en aparecer:

```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

element = WebDriverWait(driver, 10).until(
    EC.visibility_of_element_located((By.NAME, "username"))
)

element.send_keys("Admin")
```

---

# 11. Obtener valores de inputs

```python
value = driver.find_element(By.NAME, "username").get_attribute("value")
print(value)
```

---

# 12. Validaciones útiles

Ver si está visible:

```python
element.is_displayed()
```

Ver si está habilitado:

```python
element.is_enabled()
```

Ver si está seleccionado:

```python
element.is_selected()
```

---

# 13. Ejemplo completo

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import Select

driver = webdriver.Chrome()
driver.get("https://example.com/form")

# Text input
driver.find_element(By.NAME, "username").send_keys("Admin")

# Password
driver.find_element(By.NAME, "password").send_keys("123456")

# Textarea
driver.find_element(By.NAME, "message").send_keys("Hola")

# Select
select = Select(driver.find_element(By.ID, "country"))
select.select_by_visible_text("México")

# Radio
driver.find_element(By.XPATH, "//input[@value='male']").click()

# Checkbox
checkbox = driver.find_element(By.NAME, "terms")
if not checkbox.is_selected():
    checkbox.click()

# File upload
driver.find_element(By.NAME, "fileUpload").send_keys("C:\\archivo.txt")

# Submit
driver.find_element(By.XPATH, "//button").click()
```

---

# Buenas prácticas

- Usar `id` o `name` antes que XPath
- Usar `WebDriverWait` en lugar de `sleep`
- Validar elementos antes de interactuar
- Evitar selectores frágiles
- Mantener pruebas independientes

---
