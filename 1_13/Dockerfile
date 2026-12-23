FROM golang:1.16

ARG PORT
ARG REQUEST_HOST

WORKDIR /backend

COPY . .

RUN go build

RUN go test ./...

ENV PORT=${PORT:-8080}
ENV REQUEST_ORIGIN=${REQUEST_ORIGIN:-https://example.comg}

EXPOSE ${PORT}

CMD ["./server"]
