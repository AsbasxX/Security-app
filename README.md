Esto funciona principalmente en local, para funcionar se debe crear una cuenta de clerk, ngrok y openai y colocar las credenciales en el archivo .env correspondiente. Así mismo se requiere node.js para el frontend y crear un entorno virtual en el backend e instalar las dependencias: 
    "clerk-backend-api>=4.2.0",
    "fastapi>=0.128.0",
    "openai>=2.14.0",
    "python-dotenv>=1.2.1",
    "sqlalchemy>=2.0.45",
    "svix>=1.84.1",
    "uvicorn>=0.40.0",
Para crear el entorno virtual se ocupo uv. Es recomendado crear el entorno virtual y descargar las dependencias con esta tecnología
