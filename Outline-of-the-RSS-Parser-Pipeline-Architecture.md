The abstract representation of how rss feed articles move through the pipeline is as follows:

![image](https://github.com/MatthewTe/rss-parsers/assets/47713353/a3213ab6-2a23-4a71-9068-71d25f2c6a53)


All services read from a central RabbitMQ message queue. This image describes what each of the service reads/writes from the message broker queue:

![image](https://github.com/MatthewTe/rss-parsers/assets/47713353/4246b731-f38a-48da-a087-3e9c80827570)
 