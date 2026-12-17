FROM golang:1.27 AS build 
#เอา golang ทั้งหมด อาจจะมีช่องโหว่
WORKDIR /src 
COPY go.mod ./ 
COPY *.go ./ 
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/app . 

FROM gcr.io/distroless/static-debian12:nonroot 
#distroless จะได้ไม่มีของแถม
COPY --from=build /out/app /app 
USER nonroot:nonroot 
#ห้ามเป็น root
EXPOSE 8080 
ENTRYPOINT ["/app"] 

#ตัวอย่างที่ดีไม่ run root และ size แค่ 350MB