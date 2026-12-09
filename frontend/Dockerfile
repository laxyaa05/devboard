# Stage 1 — build the app into static files
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2 — minimal runtime: only the built files and a dependency-free Node server.
# No npm, no global packages, no vite in the final image.
FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production PORT=4173
COPY --from=build /app/dist ./dist
COPY server.mjs ./server.mjs
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack
USER node
EXPOSE 4173
CMD ["node", "server.mjs"]
