name: Не переведено / кривой перевод
about: Сообщение о фразе, которая осталась на английском или переведена неудачно
labels: словарь
body:
  - type: input
    id: version
    attributes:
      label: Версия LM Studio
      description: меню Справка → О программе
      placeholder: 0.4.30-beta+1
    validations:
      required: true
  - type: input
    id: phrase
    attributes:
      label: Английская фраза как в программе
      description: можно скопировать из DevTools или написать со скриншота
      placeholder: Download model
    validations:
      required: true
  - type: textarea
    id: where
    attributes:
      label: Где именно в интерфейсе
      description: окно, вкладка, кнопка
    validations:
      required: true
  - type: input
    id: want
    attributes:
      label: Свой вариант перевода (необязательно)
      placeholder: Скачать модель
