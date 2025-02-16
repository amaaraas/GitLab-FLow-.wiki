#                                                                                                                                                                                                                                                                                                                                                                                    GitLab Flow como una estrategia de branching

 Apesar de que se asemeja a GitHub Flow, tiene una diferencia que lo hace unico. Y es que implementa el uso de "environments branches" como aseguramiento de calidad (QA), pre-produccion y produccion, se crean a traves de "master", cuando el proyecto está a punto de ponerse en marcha. 

La posibilidad de tener diferentes ramas por entorno permite configurar herramientas de CI (integración continua) y CD (despliegue continuo) para que se despliegue automáticamente los commits realizados en cada una de esas ramas. Si hay algun problema importante, se puede solucionar en el feature o en master, una vez corregido, hacemos merge con las ramas de los entornos.

![image](https://github.com/user-attachments/assets/ce7d8b20-2344-4de4-91d3-c638e62564ef)

# `Git Rebase`

Es uno de los comandos más utiles, ya que permite integrar cambios entre branches, cambiando juntamente, los logs de estas.

![image](https://github.com/user-attachments/assets/03ce2ef8-a6f7-4984-814a-4a49dd912528)



