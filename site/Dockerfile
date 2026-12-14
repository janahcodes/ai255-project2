# start from a box somebody already built: nginx, a small finished
# web server on the tiny alpine base. You're just changing the menu.
FROM nginx:alpine

# copy this folder (the .) onto the shelf where nginx looks for
# pages to serve. That's it: your site is now inside the box.
COPY . /usr/share/nginx/html
