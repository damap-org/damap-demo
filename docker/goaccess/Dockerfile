FROM allinurl/goaccess:1.13.1

COPY exclude_routes.txt /etc/goaccess/exclude_routes.txt
COPY docker-entrypoint.sh /

ENTRYPOINT ["/bin/sh", "/docker-entrypoint.sh"]
