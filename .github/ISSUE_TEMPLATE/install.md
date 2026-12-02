name: Не установилось / перевод пропал
about: Ошибка установки, отката или исчезновение перевода после обновления
labels: поддержка
body:
  - type: input
    id: version
    attributes:
      label: Версия LM Studio
      placeholder: 0.4.30-beta+1
    validations:
      required: true
  - type: input
    id: os
    attributes:
      label: Windows
      placeholder: Windows 11 24H2
    validations:
      required: true
  - type: textarea
    id: problem
    attributes:
      label: Что произошло
      description: текст сообщения установщика или что видите в интерфейсе
    validations:
      required: true
  - type: textarea
    id: checks
    attributes:
      label: Что уже проверено
      value: |
        - LM Studio закрыт вместе со значком в трее
        - размер файла совпадает с CHECKSUMS.txt
        - повторный запуск LMStudio-RU-Setup.exe не помог
