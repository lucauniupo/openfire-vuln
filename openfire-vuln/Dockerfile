FROM eclipse-temurin:11-jre-focal

ARG OPENFIRE_URL=https://github.com/igniterealtime/Openfire/releases/download/v4.7.4/openfire_4_7_4.tar.gz

RUN apt-get update && apt-get install -y curl && \
    curl -L -o /tmp/openfire.tar.gz ${OPENFIRE_URL} && \
    tar -xzf /tmp/openfire.tar.gz -C /usr/share/ && \
    rm /tmp/openfire.tar.gz && \
    apt-get remove -y curl && apt-get autoremove -y && rm -rf /var/lib/apt/lists/*

WORKDIR /usr/share/openfire

# Overwrite configuration (in this way will redirect to admin login page)
# Exploit works when server is not configured too.
COPY openfire.xml conf/openfire.xml

RUN chmod +x bin/openfire

# Copy flag in a folder accessible only by admins
COPY flag.txt /usr/share/openfire/plugins/admin/webapp/flag.txt

EXPOSE 9090 9091 5222 7777 7443 7070

CMD ["bin/openfire", "run"]
