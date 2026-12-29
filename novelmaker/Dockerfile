FROM node:22-alpine

# Install git without caching package index files

RUN apk add --no-cache git && \
	git clone https://github.com/maniesoft/Novelmaker-public.git && \
	cd Novelmaker-public && npm install && npm run build

ENV NOVELMAKER_DATA=/config/
ENV HOST=0.0.0.0
WORKDIR /Novelmaker-public
CMD ["npm", "start"]