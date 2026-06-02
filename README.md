![Celery Logo](https://st.hostman.com/cloud-static/apps-logo/celery.svg)

# Celery

An example Celery application that can be deployed to **Hostman Cloud Apps** with no configuration.

:rocket: [Create your App](https://hostman.cloud/my/apps/create)

:books: [Hostman Cloud Apps Documentation](https://hostman.com/docs/app-platform/)

## <a name="rabbit"></a>Connecting to RabbitMQ

To run the application correctly, you need to provide the environment variables for connecting to RabbitMQ.

You can rename the `.env.example` file to `.env` and fill it with your own values.

You can run RabbitMQ locally in [Docker](https://hub.docker.com/_/rabbitmq) or connect it as a service in [Hostman Cloud](https://hostman.cloud/my/database/create?type=rabbitmq).

## <a name="dev"></a>Running the project locally

```bash
# install dependencies
pip3 install -r requirements.txt --break-system-packages

# run the application
celery -A tasks worker --loglevel=INFO
```
