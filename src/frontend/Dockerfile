FROM node:20-alpine As frontend_build
ARG BACKEND
WORKDIR /app
COPY . /app
RUN rm -rf /app/node_modules /app/*/node_modules /app/packages/*/node_modules
# pnpm workspace build (registry comes from .npmrc; packageManager pins the version).
RUN corepack enable && corepack prepare pnpm@9.15.9 --activate
RUN cd /app && pnpm install --frozen-lockfile
RUN cd /app && pnpm add @rollup/rollup-linux-x64-musl -w
RUN cd /app && pnpm --filter bisheng build && pnpm --filter bishengchat build

FROM nginx
COPY --from=frontend_build /app/platform/build/ /usr/share/nginx/html/platform
COPY --from=frontend_build /app/client/build/ /usr/share/nginx/html/client
COPY /nginx.conf /etc/nginx/conf.d/default.conf
