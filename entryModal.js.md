**entryModal.js** - для вывода типовой информации в модальном окне bootstrap.

**Зависимости:** bootstrap, jQuery

**Использование:** <br>
1. В элемент добавить атрибут name-open="id", где name - Уникальное название блока, id - id материала
2. В модальное окно добавляем атрибут entry-modal="name", где name - Уникальное название блока
2. Запускаем скрипт: `entryModal.set(object)`

**object:**<br>
`name: Уникальное название блока`<br>
`data: Функция для получения данных материала: function (id, callback) {`<br>
    `ajax('/api/entry/' + id, callback);`<br>
`}`<br>
`html: Функция для вставки данных в модальное окно: function (modal, data) {`<br>
    `modal.find('[video-name]').html(data.name);`<br>
`}`<br>

**Пример:**<br>
**1: Список материалов**<br>
`<div class="items">`<br>
    `<div class="item" name-photo="1"></div>`<br>
    `<div class="item" name-photo="2"></div>`<br>
    `...`<br>
`</div>`<br>

**2: Модальное окно**<br>
`<div class="modal" entry-modal="photo">`<br>
`<div class="modal-dialog" role="document">`<br>
    `<div class="modal-content">`<br>
        `<div class="modal-body">`<br>
            `<div photo-name>Загрузка..</div>`<br>
        `</div>`<br>
    `</div>`<br>
`</div>`<br>
`</div>`<br>

**3: Скрипт**<br>
`entryModal.set({`<br>
    `name: 'photo',`<br>
    `data: function (id, callback) {`<br>
        `ajax('/api/photo/' + id, callback);`<br>
    `},`<br>
    `html: function (modal, data) {`<br>
        `modal.find('[photo-name]').html(data.name);`<br>
    `}`<br>
`})`<br>