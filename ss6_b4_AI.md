# BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ

## Technical Learning Prompts

## 1. Nội dung Prompt học tập kiến thức kỹ thuật nâng cao do tôi thiết kế

**Prompt gửi cho AI:**

Bạn hãy đóng vai trò là một **Senior Java Backend Engineer** kiêm **Technical Mentor** cho lập trình viên mới đang học Spring Boot và Spring WebFlux.

### 1. Bối cảnh

Tôi đang xây dựng hệ thống thương mại điện tử SpeedyCart. Sau khi đơn hàng được đặt thành công, hệ thống cần đồng bộ đơn hàng sang đối tác vận chuyển bên thứ ba như Giao Hàng Nhanh hoặc Viettel Post thông qua API.

Yêu cầu của Tech Lead là không được làm chậm luồng xử lý chính của người dùng. Vì vậy, việc gọi API vận chuyển cần được thiết kế theo hướng **Asynchronous / Non-blocking** bằng `WebClient` của Spring WebFlux.

Hiện tại tôi chưa từng sử dụng `WebClient`, nên tôi cần bạn vừa giải thích kiến thức nền tảng, vừa sinh mã nguồn Java Spring Boot hoàn chỉnh.

---

### 2. Kỹ năng 1 - Level-based Explanation

Hãy giải thích cơ chế hoạt động bất đồng bộ và non-blocking của `WebClient` ở 2 cấp độ:

#### Cấp độ 1: Người mới bắt đầu

Giải thích bằng ví dụ đời sống thực tế, ví dụ như đặt món ăn tại nhà hàng:

- Blocking giống như đứng chờ tại quầy cho đến khi món ăn làm xong.
- Non-blocking giống như lấy số thứ tự, quay về bàn ngồi, khi món xong thì nhân viên gọi.

Yêu cầu giải thích dễ hiểu, tránh quá nhiều thuật ngữ.

#### Cấp độ 2: Senior Developer

Giải thích bằng thuật ngữ chuyên sâu:

- Event Loop
- Non-blocking I/O
- Reactive Streams
- Backpressure
- `Mono`
- `Flux`
- Reactor Netty
- Thread model
- Vì sao WebClient phù hợp với hệ thống có nhiều request đồng thời.

---

### 3. Kỹ năng 2 - Comparative Analysis

Hãy lập bảng so sánh chi tiết giữa `RestTemplate` và `WebClient`.

Tiêu chí so sánh bắt buộc:

- Cơ chế xử lý request.
- Blocking hay non-blocking.
- Mức tiêu thụ thread.
- Mức tiêu thụ RAM.
- Khả năng xử lý 10,000 request đồng thời.
- Khả năng mở rộng.
- Độ phức tạp khi lập trình.
- Trường hợp nên sử dụng.

Yêu cầu giải thích rõ vì sao `RestTemplate` dễ gây tốn thread khi hệ thống phải chờ API bên thứ ba phản hồi, còn `WebClient` có thể xử lý hiệu quả hơn trong các tình huống I/O-bound.

---

### 4. Kỹ năng 3 - Practical Examples

Hãy viết mã nguồn Java Spring Boot hoàn chỉnh cho class `DeliveryIntegrationService` sử dụng `WebClient` để gửi thông tin đơn hàng sang API vận chuyển bằng HTTP POST.

Ràng buộc kỹ thuật:

1. Sử dụng Spring Boot.
2. Sử dụng `WebClient`.
3. Gửi POST request đến endpoint `/api/v1/shipments`.
4. Dữ liệu gửi đi là `DeliveryRequest`.
5. Dữ liệu nhận về là `DeliveryResponse`.
6. Không hard-code base URL và token trong code.
7. Base URL và token phải lấy từ `application.yml`.
8. Cấu hình Connection Timeout là 5 giây.
9. Cấu hình Response Timeout là 5 giây.
10. Có cơ chế retry tối đa 3 lần nếu gặp lỗi mạng, timeout hoặc HTTP 5xx.
11. Không retry nếu lỗi HTTP 4xx vì đây thường là lỗi dữ liệu request.
12. Ghi log bằng Lombok `@Slf4j`:
    - INFO khi bắt đầu gửi yêu cầu.
    - INFO khi gửi thành công.
    - WARN trước mỗi lần retry.
    - ERROR khi thất bại sau khi retry.

13. Method chính nên trả về `Mono<DeliveryResponse>` để giữ non-blocking.
14. Có thể cung cấp thêm method fire-and-forget để gọi sau khi đơn hàng đặt thành công mà không chặn người dùng.

---

### 5. Kỹ năng 4 - Verification / Best Practices

Sau khi sinh code, hãy giải thích:

- Vì sao không nên gọi `.block()` trong luồng xử lý chính.
- Khi nào có thể dùng `.subscribe()`.
- Vì sao nên tách `WebClient` config ra thành bean riêng.
- Vì sao retry chỉ nên áp dụng cho lỗi tạm thời.
- Những lỗi production cần chú ý như timeout, retry storm, duplicate shipment, idempotency key.

---

### 6. Định dạng đầu ra

Hãy trả lời theo cấu trúc:

1. Giải thích cấp độ 1 cho người mới.
2. Giải thích cấp độ 2 cho Senior Developer.
3. Bảng so sánh `RestTemplate` và `WebClient`.
4. Mã nguồn hoàn chỉnh gồm:
   - `application.yml`
   - `DeliveryClientProperties`
   - `DeliveryWebClientConfig`
   - `DeliveryIntegrationService`
   - `DeliveryRequest`
   - `DeliveryResponse`
   - Custom exception nếu cần

5. Giải thích ngắn gọn các điểm production-ready trong code.
6. Kết luận.

---

## 2. Minh chứng chạy thực tế: Text log phản hồi của AI

## 2.1. Giải thích cấp độ 1 cho người mới bắt đầu

`RestTemplate` theo kiểu blocking giống như khi bạn đến nhà hàng gọi món và đứng chờ ngay tại quầy cho đến khi món ăn được làm xong. Trong lúc chờ, bạn không thể làm việc khác. Nếu có 10,000 khách cùng đứng chờ, quầy sẽ bị quá tải, nhân viên không thể phục vụ hiệu quả.

`WebClient` theo kiểu non-blocking giống như bạn gọi món, lấy số thứ tự rồi quay về bàn ngồi. Trong lúc bếp đang nấu, bạn không cần đứng chờ ở quầy. Khi món ăn xong, nhân viên sẽ gọi bạn ra nhận món.

Trong hệ thống SpeedyCart, việc gọi API vận chuyển cũng tương tự. Nếu hệ thống đặt đơn xong rồi phải đứng chờ API vận chuyển phản hồi, người dùng sẽ thấy website bị chậm. Với `WebClient`, hệ thống có thể gửi yêu cầu sang đối tác vận chuyển, sau đó tiếp tục xử lý các việc khác. Khi API vận chuyển phản hồi, hệ thống mới xử lý kết quả.

Nói đơn giản:

- Blocking: Gửi request rồi đứng chờ.
- Non-blocking: Gửi request rồi tiếp tục làm việc khác, khi có kết quả thì xử lý sau.

---

## 2.2. Giải thích cấp độ 2 cho Senior Developer

`WebClient` là HTTP client reactive trong Spring WebFlux. Nó hoạt động dựa trên Reactor và thường sử dụng Reactor Netty làm HTTP client phía dưới.

Về mặt kỹ thuật, `WebClient` sử dụng mô hình non-blocking I/O. Khi gửi request đến API vận chuyển, thread xử lý không bị giữ lại để chờ response. Thay vào đó, request được đăng ký với event loop. Khi hệ điều hành báo rằng socket đã có dữ liệu phản hồi, event loop sẽ kích hoạt callback tương ứng trong reactive pipeline.

Các khái niệm chính:

### Event Loop

Event Loop là cơ chế dùng một số lượng nhỏ thread để theo dõi nhiều kết nối I/O. Thay vì mỗi request cần một thread riêng để chờ, event loop có thể quản lý nhiều kết nối cùng lúc.

### Non-blocking I/O

Non-blocking I/O nghĩa là thread không bị khóa trong lúc chờ dữ liệu từ network. Điều này rất phù hợp với các nghiệp vụ I/O-bound như gọi API vận chuyển, API thanh toán, API email hoặc API SMS.

### Reactive Streams

Reactive Streams là chuẩn xử lý dữ liệu bất đồng bộ theo luồng, có hỗ trợ backpressure. Backpressure giúp consumer báo cho producer biết tốc độ xử lý của mình, tránh việc producer đẩy dữ liệu quá nhanh gây quá tải.

### Mono và Flux

Trong Project Reactor:

- `Mono<T>` đại diện cho luồng bất đồng bộ trả về 0 hoặc 1 phần tử.
- `Flux<T>` đại diện cho luồng bất đồng bộ trả về 0 đến nhiều phần tử.

Với API vận chuyển, mỗi request tạo vận đơn thường trả về một kết quả, vì vậy `Mono<DeliveryResponse>` là lựa chọn phù hợp.

### Vì sao WebClient phù hợp với 10,000 request đồng thời?

Khi có 10,000 đơn hàng cần đồng bộ sang đối tác vận chuyển, phần lớn thời gian hệ thống là chờ network. Nếu dùng blocking client, nhiều thread sẽ bị giữ lại để chờ phản hồi. Nếu dùng non-blocking client, hệ thống có thể dùng ít thread hơn để quản lý nhiều kết nối, nhờ đó tiết kiệm RAM và tăng khả năng mở rộng.

---

## 2.3. Bảng so sánh RestTemplate và WebClient

| Tiêu chí                       | RestTemplate                                               | WebClient                                                                           |
| ------------------------------ | ---------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Cơ chế xử lý request           | Gửi request và chờ response trả về                         | Gửi request, đăng ký callback/reactive pipeline, xử lý khi có response              |
| Blocking / Non-blocking        | Blocking                                                   | Non-blocking                                                                        |
| Mô hình lập trình              | Imperative, tuần tự                                        | Reactive, bất đồng bộ                                                               |
| Thread khi chờ API phản hồi    | Thread bị giữ lại trong lúc chờ                            | Thread được giải phóng, event loop xử lý khi có dữ liệu                             |
| Mức tiêu thụ RAM               | Cao hơn khi có nhiều request đồng thời vì cần nhiều thread | Thấp hơn trong bài toán I/O-bound vì dùng ít thread hơn                             |
| Xử lý 10,000 request đồng thời | Dễ cạn thread pool nếu mỗi request phải chờ API lâu        | Phù hợp hơn vì có thể xử lý nhiều connection bằng ít thread                         |
| Khả năng mở rộng               | Thấp hơn trong hệ thống gọi nhiều API bên ngoài            | Cao hơn trong hệ thống I/O-bound                                                    |
| Độ dễ học                      | Dễ học hơn                                                 | Khó hơn vì cần hiểu Mono, Flux, reactive pipeline                                   |
| Retry/timeout bất đồng bộ      | Có thể làm được nhưng thường theo hướng blocking           | Tích hợp tốt với Reactor operators như timeout, retryWhen                           |
| Streaming                      | Không phù hợp bằng WebClient                               | Hỗ trợ tốt streaming với Flux                                                       |
| Trường hợp nên dùng            | Ứng dụng nhỏ, logic đơn giản, ít request đồng thời         | Microservices, API gateway, hệ thống có nhiều request đồng thời, gọi API bên thứ ba |

---

## 2.4. Mã nguồn hoàn chỉnh

### 2.4.1. application.yml

```yaml id="7ix10w"
delivery:
  client:
    base-url: https://partner-delivery.example.com
    token: ${DELIVERY_API_TOKEN}
    connect-timeout-ms: 5000
    response-timeout-seconds: 5
    retry-max-attempts: 3
    retry-backoff-ms: 500
```

---

### 2.4.2. DeliveryClientProperties.java

```java id="a9m2d9"
package com.speedycart.delivery;

import lombok.Getter;
import lombok.Setter;
import org.springframework.boot.context.properties.ConfigurationProperties;

@Getter
@Setter
@ConfigurationProperties(prefix = "delivery.client")
public class DeliveryClientProperties {

    private String baseUrl;
    private String token;
    private int connectTimeoutMs = 5000;
    private int responseTimeoutSeconds = 5;
    private long retryMaxAttempts = 3;
    private long retryBackoffMs = 500;
}
```

---

### 2.4.3. DeliveryWebClientConfig.java

```java id="kueenq"
package com.speedycart.delivery;

import io.netty.channel.ChannelOption;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.netty.http.client.HttpClient;

import java.time.Duration;

@Configuration
@RequiredArgsConstructor
@EnableConfigurationProperties(DeliveryClientProperties.class)
public class DeliveryWebClientConfig {

    private final DeliveryClientProperties properties;

    @Bean
    public WebClient deliveryWebClient() {
        HttpClient httpClient = HttpClient.create()
                // Connection timeout: tối đa 5 giây để thiết lập kết nối TCP.
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, properties.getConnectTimeoutMs())
                // Response timeout: tối đa 5 giây để chờ phản hồi từ server.
                .responseTimeout(Duration.ofSeconds(properties.getResponseTimeoutSeconds()));

        return WebClient.builder()
                .baseUrl(properties.getBaseUrl())
                .clientConnector(new ReactorClientHttpConnector(httpClient))
                .defaultHeader(HttpHeaders.AUTHORIZATION, "Bearer " + properties.getToken())
                .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
                .defaultHeader(HttpHeaders.ACCEPT, MediaType.APPLICATION_JSON_VALUE)
                .build();
    }
}
```

---

### 2.4.4. DeliveryIntegrationService.java

```java id="p9df3i"
package com.speedycart.delivery;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatusCode;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import org.springframework.web.reactive.function.client.WebClientRequestException;
import reactor.core.Exceptions;
import reactor.core.publisher.Mono;
import reactor.util.retry.Retry;

import java.time.Duration;
import java.util.concurrent.TimeoutException;

@Slf4j
@Service
@RequiredArgsConstructor
public class DeliveryIntegrationService {

    private final WebClient deliveryWebClient;
    private final DeliveryClientProperties properties;

    /**
     * Gửi thông tin đơn hàng sang đối tác vận chuyển theo kiểu non-blocking.
     *
     * Method này trả về Mono<DeliveryResponse>, không gọi block(),
     * vì vậy không làm chậm thread xử lý chính.
     */
    public Mono<DeliveryResponse> createShipment(DeliveryRequest request) {
        log.info("Start sending delivery request. orderId={}, receiverPhone={}",
                request.getOrderId(), maskPhone(request.getReceiverPhone()));

        return deliveryWebClient.post()
                .uri("/api/v1/shipments")
                .bodyValue(request)
                .retrieve()
                .onStatus(HttpStatusCode::is4xxClientError, response ->
                        response.bodyToMono(String.class)
                                .defaultIfEmpty("Invalid delivery request")
                                .flatMap(body -> {
                                    log.error("Delivery API returned 4xx. orderId={}, status={}, body={}",
                                            request.getOrderId(), response.statusCode(), body);

                                    return Mono.error(new DeliveryClientException(
                                            "Delivery API rejected request. status="
                                                    + response.statusCode() + ", body=" + body
                                    ));
                                })
                )
                .onStatus(HttpStatusCode::is5xxServerError, response ->
                        response.bodyToMono(String.class)
                                .defaultIfEmpty("Delivery provider temporary error")
                                .flatMap(body -> {
                                    log.error("Delivery API returned 5xx. orderId={}, status={}, body={}",
                                            request.getOrderId(), response.statusCode(), body);

                                    return Mono.error(new DeliveryTemporaryException(
                                            "Delivery provider temporary error. status="
                                                    + response.statusCode() + ", body=" + body
                                    ));
                                })
                )
                .bodyToMono(DeliveryResponse.class)
                .timeout(Duration.ofSeconds(properties.getResponseTimeoutSeconds()))
                .retryWhen(buildRetrySpec(request))
                .doOnSuccess(response -> log.info(
                        "Delivery request sent successfully. orderId={}, shipmentId={}, trackingCode={}",
                        request.getOrderId(),
                        response.getShipmentId(),
                        response.getTrackingCode()
                ))
                .doOnError(error -> log.error(
                        "Delivery request failed after retries. orderId={}, reason={}",
                        request.getOrderId(),
                        error.getMessage(),
                        error
                ))
                .onErrorMap(error -> {
                    if (error instanceof DeliveryClientException) {
                        return error;
                    }

                    if (error instanceof DeliveryIntegrationException) {
                        return error;
                    }

                    return new DeliveryIntegrationException(
                            "Failed to create shipment for orderId=" + request.getOrderId(),
                            error
                    );
                });
    }

    /**
     * Fire-and-forget version:
     * Dùng khi luồng đặt hàng chính không cần chờ kết quả từ API vận chuyển.
     *
     * Lưu ý:
     * - Có thể dùng trong event listener sau khi order được tạo thành công.
     * - Trong production nên kết hợp queue/message broker để tăng độ tin cậy.
     */
    public void createShipmentAsync(DeliveryRequest request) {
        createShipment(request)
                .subscribe(
                        response -> log.info(
                                "Async delivery sync completed. orderId={}, shipmentId={}",
                                request.getOrderId(),
                                response.getShipmentId()
                        ),
                        error -> log.error(
                                "Async delivery sync failed. orderId={}, reason={}",
                                request.getOrderId(),
                                error.getMessage(),
                                error
                        )
                );
    }

    private Retry buildRetrySpec(DeliveryRequest request) {
        return Retry.backoff(
                        properties.getRetryMaxAttempts(),
                        Duration.ofMillis(properties.getRetryBackoffMs())
                )
                .filter(this::isRetryableError)
                .doBeforeRetry(signal -> log.warn(
                        "Retrying delivery request. orderId={}, attempt={}, reason={}",
                        request.getOrderId(),
                        signal.totalRetries() + 1,
                        signal.failure().getMessage()
                ))
                .onRetryExhaustedThrow((retryBackoffSpec, signal) ->
                        new DeliveryIntegrationException(
                                "Delivery API failed after "
                                        + properties.getRetryMaxAttempts()
                                        + " retries. orderId=" + request.getOrderId(),
                                signal.failure()
                        )
                );
    }

    private boolean isRetryableError(Throwable error) {
        Throwable unwrapped = Exceptions.unwrap(error);

        return unwrapped instanceof WebClientRequestException
                || unwrapped instanceof TimeoutException
                || unwrapped instanceof DeliveryTemporaryException;
    }

    private String maskPhone(String phone) {
        if (phone == null || phone.length() < 4) {
            return "****";
        }

        return "****" + phone.substring(phone.length() - 4);
    }
}
```

---

### 2.4.5. DeliveryRequest.java

```java id="kca96s"
package com.speedycart.delivery;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;

import java.math.BigDecimal;

@Getter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class DeliveryRequest {

    private Long orderId;
    private String customerId;
    private String receiverName;
    private String receiverPhone;
    private String receiverAddress;
    private BigDecimal totalAmount;
    private BigDecimal codAmount;
    private String note;
}
```

---

### 2.4.6. DeliveryResponse.java

```java id="qvx73b"
package com.speedycart.delivery;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;

@Getter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class DeliveryResponse {

    private String shipmentId;
    private String trackingCode;
    private String status;
    private String estimatedDeliveryTime;
}
```

---

### 2.4.7. DeliveryIntegrationException.java

```java id="ff7s1c"
package com.speedycart.delivery;

public class DeliveryIntegrationException extends RuntimeException {

    public DeliveryIntegrationException(String message) {
        super(message);
    }

    public DeliveryIntegrationException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

---

### 2.4.8. DeliveryClientException.java

```java id="j4ilw5"
package com.speedycart.delivery;

public class DeliveryClientException extends RuntimeException {

    public DeliveryClientException(String message) {
        super(message);
    }
}
```

---

### 2.4.9. DeliveryTemporaryException.java

```java id="6m8i0w"
package com.speedycart.delivery;

public class DeliveryTemporaryException extends RuntimeException {

    public DeliveryTemporaryException(String message) {
        super(message);
    }
}
```

---

## 2.5. Giải thích các điểm production-ready trong code

### 1. Không hard-code cấu hình

Base URL, token, timeout và số lần retry được đặt trong `application.yml`. Điều này giúp dễ thay đổi theo từng môi trường như local, staging hoặc production.

---

### 2. Có connection timeout và response timeout

Connection timeout giúp hệ thống không chờ quá lâu khi không thể kết nối đến đối tác vận chuyển.

Response timeout giúp hệ thống không bị treo nếu đối tác vận chuyển nhận request nhưng phản hồi quá chậm.

---

### 3. Retry có kiểm soát

Code chỉ retry với:

- Lỗi mạng.
- Timeout.
- HTTP 5xx từ đối tác vận chuyển.

Code không retry với HTTP 4xx vì đây thường là lỗi dữ liệu request. Nếu retry lỗi 4xx, hệ thống chỉ làm tăng tải mà không giải quyết được vấn đề.

---

### 4. Không dùng `.block()` trong luồng chính

Nếu gọi `.block()`, thread hiện tại sẽ bị chặn để chờ kết quả. Điều này làm mất lợi thế non-blocking của WebClient.

Vì vậy, method `createShipment()` trả về `Mono<DeliveryResponse>`. Caller có thể tiếp tục compose reactive pipeline hoặc xử lý kết quả sau.

---

### 5. Có fire-and-forget method

Method `createShipmentAsync()` dùng `.subscribe()` để kích hoạt request bất đồng bộ. Cách này phù hợp khi đơn hàng đã đặt thành công và người dùng không cần chờ kết quả tạo vận đơn ngay lập tức.

Tuy nhiên, trong production lớn, nên dùng message queue như Kafka, RabbitMQ hoặc Redis Stream để tăng độ tin cậy. Khi đó, sau khi đặt hàng thành công, hệ thống publish event `OrderPlacedEvent`, rồi một consumer riêng xử lý việc gọi API vận chuyển.

---

### 6. Có logging phù hợp

Code ghi:

- `INFO` khi bắt đầu gửi request.
- `INFO` khi gửi thành công.
- `WARN` trước mỗi lần retry.
- `ERROR` khi API trả lỗi hoặc thất bại sau retry.

Log cũng che bớt số điện thoại bằng hàm `maskPhone()` để hạn chế lộ dữ liệu nhạy cảm.

---

### 7. Có custom exception

Các exception được tách rõ:

- `DeliveryClientException`: lỗi 4xx, thường do request sai.
- `DeliveryTemporaryException`: lỗi 5xx, có thể retry.
- `DeliveryIntegrationException`: lỗi tổng quát khi tích hợp vận chuyển thất bại.

---

## 2.6. Lưu ý production quan trọng

### Idempotency Key

Khi retry request tạo vận đơn, có nguy cơ tạo trùng vận đơn nếu request đầu tiên đã thành công ở phía đối tác nhưng hệ thống không nhận được response do timeout.

Vì vậy, trong production nên gửi thêm idempotency key, ví dụ:

```text id="hgntkf"
Idempotency-Key: order-{orderId}
```

Khi đó, nếu retry cùng một đơn hàng, phía đối tác có thể nhận biết đây là request lặp và không tạo vận đơn mới.

---

### Retry Storm

Nếu đối tác vận chuyển bị sập hoàn toàn, nhiều service cùng retry liên tục có thể gây retry storm. Để hạn chế, nên dùng:

- Backoff.
- Jitter.
- Circuit breaker.
- Queue để xử lý lại sau.

---

### Queue-based Architecture

Kiến trúc tốt hơn cho hệ thống lớn:

```text id="acqa8d"
Order Service
    -> Save Order
    -> Publish OrderPlacedEvent
    -> Delivery Worker consumes event
    -> Call Delivery Partner API using WebClient
    -> Save shipment result
```

Cách này giúp luồng đặt hàng của người dùng nhanh hơn và tăng khả năng retry độc lập.

---

## 3. Kết luận

`WebClient` phù hợp với bài toán tích hợp API vận chuyển bất đồng bộ vì nó hỗ trợ non-blocking I/O, reactive pipeline và khả năng xử lý nhiều request đồng thời hiệu quả hơn trong các nghiệp vụ I/O-bound.

So với `RestTemplate`, `WebClient` khó học hơn nhưng phù hợp hơn cho hệ thống thương mại điện tử có nhiều đơn hàng cần đồng bộ sang dịch vụ bên thứ ba. Với SpeedyCart, cách triển khai tốt là tách `WebClient` thành bean riêng, cấu hình timeout rõ ràng, retry có kiểm soát, ghi log đầy đủ và cân nhắc dùng message queue để đảm bảo độ tin cậy trong môi trường production.
