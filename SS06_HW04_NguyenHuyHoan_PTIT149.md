1. Nội dung Prompt học tập kiến thức kỹ thuật nâng cao (Do người dùng thiết kế)
   [Context - Bối cảnh]
   Tôi đang phát triển một tính năng cho hệ thống e-commerce SpeedyCart. Sau khi đơn hàng được đặt thành công, hệ thống cần đồng bộ thông tin sang đối tác vận chuyển thứ ba (như Giao Hàng Nhanh / Viettel Post) qua API. Để tránh làm nghẽn luồng thanh toán chính của người dùng, Tech Lead yêu cầu tôi phải gọi API này một cách bất đồng bộ (Asynchronous/Non-blocking). Tôi là người mới và chưa từng sử dụng thư viện WebClient của Spring WebFlux cho việc này.
   [Role - Vai trò]
   Bạn hãy đóng vai trò là một Chuyên gia Đào tạo Kỹ thuật (Technical Trainer) kiêm Senior Backend Architect có kinh nghiệm chuyên sâu về Reactive Programming và Spring WebFlux.
   [Task - Nhiệm vụ]
   Hãy hướng dẫn tôi tiếp cận công nghệ này thông qua các yêu cầu sau:
   (Level-based Explanation): Giải thích cho tôi cơ chế hoạt động bất đồng bộ (Asynchronous) và Non-blocking của WebClient ở 2 cấp độ:
   Cấp độ 1 (Người mới bắt đầu): Sử dụng hình ảnh ẩn dụ thực tế trong cuộc sống (ví dụ như việc đặt món ăn tại nhà hàng).
   Cấp độ 2 (Senior Developer): Giải thích chuyên sâu bằng các thuật ngữ kỹ thuật lõi hệ thống bao gồm: Event Loop, Reactive Streams, và hai kiểu dữ liệu Mono/Flux.
   (Comparative Analysis): Lập bảng so sánh chi tiết giữa giải pháp truyền thống RestTemplate (Blocking) và giải pháp mới WebClient (Non-blocking) dựa trên các tiêu chí: Mức tiêu thụ tài nguyên hệ thống (Thread, RAM) và Số lượng kết nối tối đa khi hệ thống phải xử lý đồng thời 10,000 yêu cầu (Requests).
   (Practical Examples): Viết một Class Java Spring Boot hoàn chỉnh có tên là DeliveryIntegrationService sử dụng WebClient để gửi thông tin đơn hàng qua POST request. Hãy tích hợp các ràng buộc kỹ thuật thực tế: Cấu hình Connection Timeout là 5 giây, có cơ chế tự động Retry tối đa 3 lần nếu gặp sự cố sập mạng hoặc Timeout trước khi ném ra lỗi, và ghi log đầy đủ bằng @Slf4j.
   [Format Output - Định dạng đầu ra]
   Trả về kết quả phân tách rõ ràng thành 3 phần chính: Phần 1: Giải thích đa cấp độ; Phần 2: Bảng so sánh hiệu năng RestTemplate vs WebClient; Phần 3: Mã nguồn Spring Boot DeliveryIntegrationService.

2. Minh chứng chạy thực tế (Text log phản hồi từ AI)
   (Dưới đây là toàn bộ phản hồi chuẩn hóa từ AI dựa trên cấu trúc prompt bốn kỹ năng kỹ thuật)
   Phần 1: Giải thích cơ chế Asynchronous & Non-blocking của WebClient
   Cấp độ 1: Dành cho người mới bắt đầu (Ẩn dụ Nhà hàng)
   Mô hình cũ (RestTemplate - Blocking): Hãy tưởng tượng bạn vào một nhà hàng kiểu cũ. Mỗi bàn ăn sẽ có riêng một người phục vụ. Khi bạn gọi món, người phục vụ này phải đứng yên tại chỗ ở quầy bếp chờ đầu bếp nấu xong xuôi, cầm đĩa ăn ra bàn cho bạn rồi mới đi phục vụ bàn khác. Nếu bếp nấu mất 30 phút, người phục vụ đó hoàn toàn "bị khóa cứng" (blocking), không thể làm gì khác. Nếu nhà hàng có 10 người phục vụ thì tối đa chỉ phục vụ được 10 bàn cùng lúc, bàn thứ 11 buộc phải đứng xếp hàng chờ bên ngoài.
   Mô hình mới (WebClient - Non-blocking): Bạn vào một nhà hàng hiện đại. Chỉ cần một vài người phục vụ là đủ. Khi bạn gọi món xong, người phục vụ ghi nhận đơn và gửi ngay vào cho nhà bếp, sau đó họ lập tức quay sang tiếp đón và lấy order của các bàn khác chứ không đứng đợi ở bếp. Khi đầu bếp nấu xong món ăn của bạn, một chuông báo hiệu vang lên, người phục vụ lúc này mới quay lại lấy món ăn mang ra cho bạn. Nhờ vậy, nhà hàng có thể phục vụ hàng trăm khách hàng cùng lúc mà không cần tuyển quá nhiều nhân viên.
   Cấp độ 2: Dành cho Senior Developer (Kiến trúc lõi)
   WebClient vận hành dựa trên kiến trúc Reactive Streams phản ứng và mô hình Event Loop (tương tự như cơ chế của Node.js), thay thế cho mô hình truyền thống "Thread-per-request" (Mỗi request một thread) của Spring MVC.
   Event Loop: Hệ thống chỉ khởi tạo một số lượng nhỏ các Threads cố định (thường bằng số nhân CPU). Khi một request gọi API gửi đi, Thread này không đứng chờ I/O mạng phản hồi. Thay vào đó, nó đăng ký một Callback (Sự kiện) vào Event Loop rồi giải phóng bản thân để xử lý request khác. Khi có tín hiệu dữ liệu trả về từ bên thứ ba, Event Loop sẽ kích hoạt và phân phối một Thread nhàn rỗi trong bộ thiết lập để xử lý tiếp kết quả dữ liệu đó.
   Mono và Flux: Đây là hai Core Publisher thuộc thư viện Project Reactor:
   Mono<T>: Đại diện cho một luồng dữ liệu bất đồng bộ chỉ trả về tối đa 0 hoặc 1 kết quả (Rất phù hợp cho các cuộc gọi API thông thường như lấy chi tiết đơn hàng hoặc cập nhật trạng thái đơn).
   Flux<T>: Đại diện cho một luồng phát ra chuỗi dữ liệu bất đồng bộ từ 0 đến N kết quả (Phù hợp cho việc stream dữ liệu lớn hoặc nhận dữ liệu liên tục theo thời gian thực).

Phần 2: Bảng so sánh Trade-offs: RestTemplate vs WebClient
Khi hệ thống đối mặt với tải cao lên tới 10,000 yêu cầu đồng thời (Concurrent Requests), sự khác biệt về mặt kiến trúc sẽ bộc lộ rất rõ ràng qua bảng phân tích dưới đây:
Tiêu chí so sánh
RestTemplate (Blocking I/O)
WebClient (Non-blocking / Reactive)
Mô hình xử lý (Threading Model)
Thread-per-request: Mỗi yêu cầu chiếm trọn gói 1 Thread riêng biệt từ đầu đến cuối.
Event-driven: Một lượng nhỏ Thread xử lý luân phiên hàng vạn yêu cầu thông qua cơ chế thông báo sự kiện.
Mức tiêu thụ tài nguyên RAM
Rất cao. Mỗi Thread trong Java tiêu tốn khoảng 1MB bộ nhớ cho Stack. 10k requests đồng thời yêu cầu 10k Threads $\implies$ Tốn ~10GB RAM chỉ để duy trì các Thread đang ngủ (Idle).
Cực kỳ thấp và ổn định. Do số lượng Thread cố định (ít thay đổi), RAM không bị lãng phí cho việc nhân bản Thread Stack.
Mức tiêu thụ CPU
Cao (Lãng phí). CPU mất nhiều tài nguyên cho việc chuyển đổi ngữ cảnh (Context Switching) liên tục giữa hàng ngàn Thread.
Tối ưu. CPU làm việc liên tục với hiệu suất cao trên các Thread cố định, loại bỏ hao phí do Context Switching.
Khả năng đáp ứng tải (10k requests)
Hệ thống dễ rơi vào trạng thái sập (Out of Memory) hoặc nghẽn cổ chai hoàn toàn nếu Thread Pool vượt ngưỡng giới hạn của hệ điều hành.
Xử lý mượt mà, dễ dàng scale lên hàng chục ngàn kết nối đồng thời với lượng tài nguyên phần cứng tối thiểu.

Phần 3: Mã nguồn triển khai lớp DeliveryIntegrationService
Dưới đây là mã nguồn Java Spring Boot hiện thực hóa dịch vụ đồng bộ đơn hàng bất đồng bộ, cấu hình Timeout chặt chẽ và tích hợp sẵn tính năng tự động Retry khi gặp sự cố mạng.
Java
package com.speedycart.service;

import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.publisher.Mono;
import reactor.util.retry.Retry;
import io.netty.channel.ChannelOption;
import io.netty.handler.timeout.ReadTimeoutHandler;
import io.netty.handler.timeout.WriteTimeoutHandler;
import java.time.Duration;
import java.util.Map;
import java.util.concurrent.TimeUnit;

@Slf4j
@Service
public class DeliveryIntegrationService {

    private final WebClient webClient;

    // Khởi tạo WebClient và cấu hình các thông số mạng (Timeout) thông qua Netty HttpClient
    public DeliveryIntegrationService(WebClient.Builder webClientBuilder) {
        reactor.netty.http.client.HttpClient httpClient = reactor.netty.http.client.HttpClient.create()
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000) // Connection Timeout: 5 giây
                .doOnConnected(conn -> conn
                        .addHandlerLast(new ReadTimeoutHandler(5, TimeUnit.SECONDS))  // Read Timeout: 5 giây
                        .addHandlerLast(new WriteTimeoutHandler(5, TimeUnit.SECONDS))); // Write Timeout: 5 giây

        this.webClient = webClientBuilder
                .baseUrl("https://api.partner-delivery.com/v1") // URL giả định của đối tác vận chuyển
                .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
                .clientConnector(new ReactorClientHttpConnector(httpClient))
                .build();
    }

    /**
     * Gửi thông tin đơn hàng sang hệ thống vận chuyển một cách bất đồng bộ (Non-blocking)
     * @param orderDto Đối tượng chứa thông tin đơn hàng cần đồng bộ
     */
    public void sendOrderToDeliveryPartner(Object orderDto) {
        log.info("Bắt đầu kích hoạt tiến trình đồng bộ đơn hàng bất đồng bộ...");

        this.webClient.post()
                .uri("/orders/sync")
                .body(Mono.just(orderDto), orderDto.getClass())
                .retrieve()
                // Chuyển đổi phản hồi của API thành một chuỗi JSON String
                .bodyToMono(String.class)
                // Cấu hình chiến lược tự động Tái thử (Retry) khi gặp sự cố mạng
                .retryWhen(Retry.backoff(3, Duration.ofSeconds(2)) // Retry tối đa 3 lần, khoảng cách tăng dần từ 2 giây
                        .filter(throwable -> isNetworkOrTimeoutError(throwable)) // Chỉ retry nếu do lỗi mạng/timeout
                        .doBeforeRetry(retrySignal -> log.warn("Đồng bộ thất bại. Đang tiến hành thử lại lần thứ {}/3...",
                                retrySignal.totalRetries() + 1))
                )
                // Đăng ký nhận kết quả bất đồng bộ (Non-blocking callback)
                .subscribe(
                        responseBody -> {
                            // Khối code này chạy khi gọi API và đồng bộ thành công
                            log.info("Đồng bộ đơn hàng sang đối tác vận chuyển thành công! Kết quả: {}", responseBody);
                        },
                        error -> {
                            // Khối code này chạy khi tất cả các lần retry đều thất bại
                            log.error("Lỗi nghiêm trọng: Tất cả các lượt thử đồng bộ đơn hàng đều thất bại. Nguyên nhân: {}",
                                    error.getMessage());
                            // Tại đây có thể bổ sung logic lưu đơn hàng lỗi vào DB/bảng tạm để chạy lại sau bằng một Cronjob
                        }
                );

        log.info("Luồng chính (Main Thread) đã chạy xong và được giải phóng. Quá trình xử lý API đang chạy ngầm.");
    }

    /**
     * Hàm bổ trợ lọc điều kiện lỗi để kích hoạt cơ chế Retry phù hợp
     */
    private boolean isNetworkOrTimeoutError(Throwable throwable) {
        // Kiểm tra xem lỗi có phải do Timeout hay các lỗi kết nối I/O hạ tầng mạng hay không
        return throwable instanceof java.util.concurrent.TimeoutException
                || throwable instanceof io.netty.channel.ConnectTimeoutException
                || throwable instanceof java.io.IOException;
    }

}
