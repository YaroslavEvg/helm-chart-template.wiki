# Tutorial - Создание нового приложения в ArgoCD

## Предварительные условия

Убедись в том, что выполнены все необходимые предварительные условия:

- Имеешь доступные права в нужный ArgoCD.
- У тебя есть название и токен от целевого репозитория.
- Готовы и проверены шаблоны Helm Charts.

## Часть 1. Добавление репозитория в ArgoCD

Чтобы иметь доступ к репозиторию из ArgoCD, его нужно добавить:

1. Установи стандартный браузер для работы по умолчанию (или например, Google Chrome).

2. В терминале выполните команду для подключения к ArgoCD:
   ```bash
   argocd login --sso --insecure --grpc-web argocd.ru
   ```

3. Подтверди соединение без SSL и выполни вход в браузере. Должно отобразиться "зеленое окно":
   ![login_argocd](../uploads/55b7b2317602d90b12e5749196179c80/login_argocd.png)

4. Убедись в успешной авторизации по следующему логу в консоли:
   ```bash
   Opening browser for authentication
   Performing authorization_code flow login: https://argocd.ru/api/dex/auth?access_type=offline&client_id=argo-cd-cli&code_challenge=B6MhZCfvC6nIeF2NAM0Ssa8&code_challenge_method=S256&redirect_uri=http%3A%2F%2Flocalhost%3A8085%2Fauth%2Fcallback&response_type=code&scope=openid+profile+email+groups+offline_access&state=FQmvIGircnibfELJWcgjggbV
   Authentication successful
   'YaroslavEvg' logged in successfully
   Context 'argocd.ru' updated
   ```

5. Теперь добавляем URL целевого репозитория в ArgoCD, за которым ArgoCD будет следить:
   ```bash
      argocd repo add $repo_url --username $new_login --password $new_pass --grpc-web --upsert --project $project_name
   ```
   где:
   * `$repo_url` - `https://git.ru/devops/helm-examples.git`
   * `$new_login` - Имя токена к репозиторию
   * `$new_pass` - Сам токен репозитория
   * `$project_name` - Имя проекта в ArgoCD

## Часть 2. Создание приложения в ArgoCD

Создание непосредственно приложения ArgoCD:

1. Перейди в папку `charts/application_argocd`.

2. Используй следующую команду для создания приложения, где:
   ```bash
      argocd app create -f executor-no-secret.yaml --grpc-web
   ```
   где:
   * `executor-no-secret.yaml` - имя файла yaml с настройками приложения, c заголовком:
     ```yaml
        apiVersion: argoproj.io/v1alpha1
        kind: Application
     ```
3. Поздравляем, приложение создано!
