# Управление учебным репозиторием GitHub через Terraform

Конфигурация практической работы №13 описывает публичный репозиторий
`devops-terraform-lab`, защиту ветки `main`, приглашение проверяющего и webhook.
Для запуска требуются Terraform 1.6 или новее и учётная запись GitHub.

Webhook подписан на `issues` и `pull_request`. В итоговой конфигурации он отключён
через `active = false` после проверки доставки. Для повторения этой проверки в
учебном репозитории сначала установите `active = true`, проверьте и примените план.

## Запуск

1. Выполните `umask 077` и `cp terraform.tfvars.example terraform.tfvars`.
   Укажите свой логин, логин проверяющего и HTTPS-адрес учебного обработчика webhook.
2. Передайте действующий GitHub-токен classic через переменную окружения
   `GITHUB_TOKEN` текущего терминала. Для этой конфигурации используются
   `public_repo` и `read:org`. В zsh ввод выполняется без отображения символов.

   ```zsh
   read -rs 'GITHUB_TOKEN?GitHub token: ' && export GITHUB_TOKEN
   printf '\n'
   ```

3. Инициализируйте проект, проверьте конфигурацию и просмотрите план.

   ```sh
   terraform init
   terraform fmt -check
   terraform validate
   terraform plan -out=lab.tfplan
   terraform show lab.tfplan
   ```

4. Убедитесь, что план содержит только ожидаемые действия, и примените его.

   ```sh
   terraform apply lab.tfplan
   terraform state list
   terraform output repository_url
   terraform plan -detailed-exitcode
   ```

Для новой инфраструктуры имя `devops-terraform-lab` должно быть свободно.
Для существующих ресурсов нужен исходный `terraform.tfstate` либо импорт объектов
по правилам провайдера. Клонирование возвращает конфигурацию, а состояние хранится
отдельно. Сохраняйте `terraform.tfvars`, state и планы в защищённом локальном каталоге.
В Git входят файлы HCL, пример переменных и `.terraform.lock.hcl`. По окончании
сеанса уберите токен из окружения командой `unset GITHUB_TOKEN`.
