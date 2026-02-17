# Результат модели по папке images — Conda на Google Colab

Проект с GitHub: **[najafian-lab/fpw-dl-v1](https://github.com/najafian-lab/fpw-dl-v1)** — автоматическая оценка ширины ножек подоцитов (FPW) по снимкам электронной микроскопии.

**Важно:** выполняйте шаги строго по порядку. Каждый шаг — отдельная ячейка (если не указано иное). После смены GPU (шаг 1) сессия перезапустится и содержимое `/content` пропадёт — тогда снова выполните шаги 2, 3 и 4 по порядку.

**Если вы используете доработанную версию кода** (с флагом `--save-surface` и др.), её нужно один раз залить на свой репозиторий на GitHub и в Colab клонировать уже свой репозиторий (шаги 0 и 2 ниже).

---

0. **Залить проект на свой GitHub (один раз, на своём компьютере).**  
   Выполните в терминале в папке с проектом (если репозитория ещё нет):
   ```bash
   git init
   git add .
   git commit -m "Add fpw-dl with --save-surface and instructions"
   git branch -M main
   git remote add origin https://github.com/ВАШ_ЛОГИН/ВАШ_РЕПОЗИТОРИЙ.git
   git push -u origin main
   ```
   Создайте репозиторий на [github.com](https://github.com/new) заранее и подставьте свой логин и имя репозитория вместо `ВАШ_ЛОГИН` и `ВАШ_РЕПОЗИТОРИЙ`. Если репозиторий уже есть — достаточно `git add .`, `git commit`, `git push`.

1. **Включить GPU (сделать до установки Conda).**
   - Откройте [Google Colab](https://colab.research.google.com/), создайте или откройте ноутбук.
   - Меню **Среда выполнения** → **Сменить среду выполнения** (или *Runtime* → *Change runtime type*).
   - В **Аппаратный ускоритель** выберите **GPU** (например, T4) → **Сохранить**.
   - Сессия перезапустится. Дальше переходите к шагу 2.

2. **Склонировать репозиторий.**  
   Вставьте в ячейку и выполните (Shift+Enter).  
   **Вариант А — ваш репозиторий** (если залили доработанный код по шагу 0):
   ```python
   !cd /content && git clone https://github.com/ВАШ_ЛОГИН/ВАШ_РЕПОЗИТОРИЙ.git fpw-dl-v1
   ```
   **Вариант Б — оригинальный проект** (без доработок вроде `--save-surface`):
   ```python
   !cd /content && git clone https://github.com/najafian-lab/fpw-dl-v1.git
   ```
   В обоих случаях должна появиться папка `/content/fpw-dl-v1` с каталогами `model/` и `images/`. Свои снимки можно загрузить в Colab и положить в `images/` (через панель *Файлы* слева).

3. **Установить Miniconda и окружение проекта.**  
   В **новой** ячейке выполните (одна ячейка — все строки по порядку):
   ```python
   !wget -q https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O /tmp/miniconda.sh
   !bash /tmp/miniconda.sh -b -p /usr/local/miniconda
   # Принять условия использования каналов Anaconda (иначе env create выдаст CondaToSNonInteractiveError)
   !/usr/local/miniconda/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
   !/usr/local/miniconda/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
   !/usr/local/miniconda/bin/conda env create -f /content/fpw-dl-v1/environment.yml -y
   ```
   Дождитесь окончания (несколько минут). Предупреждение про `PYTHONPATH` можно игнорировать. При включённом GPU (шаг 1) `environment.yml` менять не нужно. Если GPU недоступен — в `environment.yml` замените `tensorflow-gpu` на `tensorflow`.

4. **Запустить обработку.**  
   Убедитесь, что все изображения в `images/` не меньше 1024×1104 пикселей (см. раздел про размер в конце инструкции).
   Если при первом запуске появилась ошибка про `protobuf` (Descriptors cannot not be created directly), в отдельной ячейке один раз выполните понижение protobuf, затем снова шаг 4:
   ```python
   !/usr/local/miniconda/envs/fpw-dl/bin/pip install 'protobuf>=3.19.0,<3.21'
   ```
   В **новой** ячейке выполните (обе строки в одной ячейке):
   ```python
   %cd /content/fpw-dl-v1
   !/usr/local/miniconda/envs/fpw-dl/bin/python analysis.py images -o output/images -bs 4
   ```
   Только маски без отчётов: в той же команде после `-bs 4` добавьте пробел и `--vskip`.

   **Визуализация «Surface»:** чтобы сохранить для каждого снимка картинку с длиной поверхности (красная кривая, длины сегментов, Surface Length, Avg Length), добавьте флаг `--save-surface`:
   ```python
   !/usr/local/miniconda/envs/fpw-dl/bin/python analysis.py images -o output/images -bs 4 --save-surface
   ```
   Файлы появятся в `output/images/prediction/` с именами вида `good_surface.png` (по одному на каждое обработанное изображение). Просмотр в ноутбуке (в новой ячейке после запуска с `--save-surface`):
   ```python
   from PIL import Image
   img = Image.open('output/images/prediction/good_surface.png')
   display(img)
   ```

5. **Где результат и как скачать.**
   - Маски: в папке `fpw-dl-v1/output/images/prediction/` — файлы `*.tiff` (два слоя: мембрана и щели).
   - Отчёты (если не использовали `--vskip`): там же — `report.json`, `report.xlsx`, `histograms.json`.
   - Скачать: слева панель **Файлы** → откройте `fpw-dl-v1` → `output` → правый клик по папке `output` или `prediction` → **Скачать**.

**Требование к размеру изображений:** каждое изображение в папке `images/` должно быть **не меньше 1024×1104** пикселей (ширина×высота). Если появляется ошибка `cannot reshape array of size ... into shape (1104, 1024, 1)` — в папке есть слишком маленькое изображение: удалите или замените его, либо задайте свой размер в `configs.json` параметром `crop_image` (например, `[600, 900]` для изображений 600×900).
