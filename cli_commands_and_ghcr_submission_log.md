# Bài 3: Thiết lập quy trình Build và Push Image lên GHCR — Nhật ký CLI nộp Portal

## 1. Thông tin nộp bài
* **Package URL:** `https://github.com/users/Thanh-hub-company/packages/container/package/payment-service`
* **Image Tag chuẩn:** `ghcr.io/thanh-hub-company/payment-service:1.0.0`
* **Tài khoản đăng nhập GHCR:** `Thanh-hub-company`

## 2. Các câu lệnh CLI đã thực hiện

### A. Đăng nhập GitHub Container Registry (`ghcr.io`) bằng PAT
```bash
docker login ghcr.io -u Thanh-hub-company
```
*(Khi terminal hỏi `Password:`, nhập Personal Access Token có quyền `write:packages`)*

### B. Tạo thư mục dự án, mã nguồn mẫu, `Dockerfile`, build và gắn tag `1.0.0`
```bash
mkdir -p ~/quickbite-project/payment-service/src/main/java/com/quickbite/payment
cd ~/quickbite-project/payment-service

cat << 'EOF' > src/main/java/com/quickbite/payment/PaymentApplication.java
package com.quickbite.payment;

import com.sun.net.httpserver.HttpServer;
import java.io.OutputStream;
import java.net.InetSocketAddress;

public class PaymentApplication {
    public static void main(String[] args) throws Exception {
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 0);
        server.createContext("/", exchange -> {
            byte[] response = "payment-service 1.0.0 is running".getBytes();
            exchange.sendResponseHeaders(200, response.length);
            try (OutputStream os = exchange.getResponseBody()) {
                os.write(response);
            }
        });
        server.start();
        System.out.println("payment-service started on port 8080");
    }
}
EOF

cat << 'EOF' > Dockerfile
FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /app
COPY src ./src
RUN mkdir -p /app/out && javac -d /app/out src/main/java/com/quickbite/payment/PaymentApplication.java \
    && jar cfe /app/out/payment-service.jar com.quickbite.payment.PaymentApplication -C /app/out .

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=builder /app/out/payment-service.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
EOF

docker build -t ghcr.io/thanh-hub-company/payment-service:1.0.0 .
```

### C. Đẩy image `1.0.0` lên GHCR
```bash
docker push ghcr.io/thanh-hub-company/payment-service:1.0.0
```