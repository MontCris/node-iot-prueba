FROM node:26-alpine

WORKDIR /app

# Primero copiamos package*.json para aprovechar la caché de Docker
COPY package*.json ./
RUN npm install

# Copiamos el resto del código
COPY . .

EXPOSE 5173

# --host es obligatorio para poder acceder desde tu navegador
CMD ["npm", "run", "dev", "--", "--host"]
