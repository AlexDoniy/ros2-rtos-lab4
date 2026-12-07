# Лабораторна робота №4 — Запуск

1. Перейдіть у каталог лабораторної роботи:
   ```bash
   cd ~/lab4
   ```

2. Запустіть контейнер із монтуванням робочого простору:
   ```bash
   docker run -it --rm -v $(pwd)/ros2_ws:/ros2_ws ros2_lab4_image
   ```

3. Усередині контейнера зберіть пакет `lab4_testing_pkg`:
   ```bash
   colcon build --packages-select lab4_testing_pkg
   ```

4. Запустіть тестування:
   ```bash
   colcon test --packages-select lab4_testing_pkg --event-handlers console_direct+
   ```