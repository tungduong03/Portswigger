# MCP server vulnerabilities

# Lỗ hổng trên MCP Server

Lỗ hổng trên MCP server là những điểm yếu trong các **Model Context Protocol (MCP) server** mà các website phơi bày ra ngoài để các trợ lý và tác tử AI (AI assistant/agent) có thể sử dụng chức năng của chúng. Về bản chất, một MCP server là một **web API**: nó tiếp nhận yêu cầu từ bất kỳ client nào có khả năng gửi, chứ không riêng gì các trợ lý AI, và vì thế nó chịu đúng những loại lỗ hổng như bất kỳ API nào khác.

Một số lỗ hổng MCP server mang tính đặc thù của giao thức. Ví dụ, một server có thể **ẩn một tool** khỏi một số người dùng nhưng lại không chặn họ gọi nó, hoặc **tin tưởng session ID** như thể đó là bằng chứng danh tính người dùng.

Trong chủ đề này, bạn sẽ học cách tương tác trực tiếp với các MCP server bằng Burp Suite, và cách tìm cũng như khai thác các lỗ hổng MCP server phổ biến.

---

## MCP là gì?

**Model Context Protocol (MCP)** là một giao thức mở cho phép các ứng dụng AI kết nối tới các tool và nguồn dữ liệu bên ngoài. Ứng dụng có thể phơi bày chức năng ra cho trợ lý AI thông qua một MCP server. MCP client bên trong trợ lý sẽ kết nối tới server và khám phá xem server có thể làm được những gì.

Một MCP server có thể cung cấp nhiều loại năng lực (capability):

- **Tools** — Các hàm có tên mà client có thể gọi kèm tham số, chẳng hạn `list_products` hay `update_email`. Khi một tool chạy, nó thường truy vấn cơ sở dữ liệu hoặc thực hiện một hành động thay mặt cho người dùng.
- **Resources** — Dữ liệu mà client có thể đọc theo URI, chẳng hạn tệp tin, bản ghi cơ sở dữ liệu, hay tài liệu.
- **Prompts** — Các mẫu prompt tái sử dụng được mà client có thể điền tham số vào.

Dưới góc nhìn bảo mật, mỗi loại trên đều tương đương với một **API endpoint**. Trợ lý AI là bên quyết định khi nào dùng chúng, nhưng không có gì ngăn kẻ tấn công tự gửi đúng những yêu cầu đó với tham số do chính hắn chọn.

---

## Cách các MCP server hoạt động

Các MCP server từ xa (remote) gửi các thông điệp **JSON-RPC 2.0** qua HTTP, thường tới một endpoint duy nhất như `/mcp`. Client gửi từng thông điệp trong phần body của một yêu cầu POST, còn server phản hồi bằng JSON hoặc bằng một luồng **server-sent events**. Ví dụ, yêu cầu dưới đây gọi một tool tên `get_product`:

```http
POST /mcp HTTP/1.1
Host: vulnerable-website.com
Content-Type: application/json
Accept: application/json, text/event-stream

{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_product","arguments":{"productId":"1"}}}
```

Có nhiều phiên bản giao thức đang được dùng, và chúng khác nhau ở cách client bắt đầu "trò chuyện" với server. Chi tiết từng phiên bản xem tại [đặc tả MCP](https://modelcontextprotocol.io/specification/latest). Những khác biệt chính ảnh hưởng tới việc kiểm thử gồm:

- Ở các phiên bản cũ, client bắt đầu bằng một yêu cầu `initialize`. Server có thể phản hồi kèm **instructions** dành cho trợ lý AI, và kèm một header `Mcp-Session-Id` mà client phải gửi trong mọi yêu cầu sau đó. Nhiều server vẫn dùng luồng này, bao gồm các server trong các lab của chúng ta.
- Phiên bản mới nhất **ép tính stateless** (không trạng thái). Client có thể gọi `server/discover` để tìm hiểu về server.

---

## Xác thực (Authorization) trong MCP

Các MCP server cần biết người dùng là ai thường mong đợi một **bearer token** trong header `Authorization`. Một số server chấp nhận API key tĩnh. Số khác đóng vai trò là một **OAuth 2.1 resource server**.

Khi một server được bảo vệ bằng OAuth nhận yêu cầu không kèm token hợp lệ, nó phản hồi `401 Unauthorized` cùng một header `WWW-Authenticate`. Header này trỏ tới **protected resource metadata** của server, trong đó lại chỉ ra authorization server. Các MCP client thường tự đăng ký với authorization server một cách tự động, bằng cơ chế **OAuth dynamic client registration** (đăng ký client động).

---

## Kiểm thử các MCP server

Để kiểm thử một MCP server, trước hết bạn phải tìm ra nó. Hãy để ý:

- Trang tài liệu hoặc trang cài đặt mô tả cách kết nối một trợ lý AI với website.
- Các đường dẫn endpoint phổ biến, như `/mcp` hoặc `/sse`.
- Các tệp metadata như `/.well-known/oauth-protected-resource`.

Sau khi tìm được endpoint, bạn có thể gửi yêu cầu trực tiếp tới nó bằng **Burp Repeater** — không cần đến trợ lý AI. Với server dùng luồng `initialize`, hãy gửi yêu cầu `initialize` trước:

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"repeater","version":"1.0"}}}
```

Để liệt kê những gì server cung cấp, dùng `tools/list`, `resources/list`, `resources/templates/list`, và `prompts/list`. Sau đó bạn có thể gọi tool, đọc resource, và lấy prompt với các tham số do bạn kiểm soát.

Khi lập bản đồ bề mặt tấn công (attack surface) của một MCP server, hãy chú ý tới:

- **Tên, phiên bản và instructions** của server. Những thứ này đôi khi mô tả các tool hoặc hành vi mà các danh sách không hé lộ.
- **Input schema** của từng tool, bao gồm cả các tham số tùy chọn mà một client bình thường sẽ không gửi.
- Yêu cầu nào **cần token**, và server phản hồi ra sao với token thiếu, không hợp lệ, hoặc hết hạn.
- Server có cấp `Mcp-Session-Id` hay không, và giá trị của nó có theo một **khuôn mẫu dễ nhận ra** hay không.

> **Mẹo:** Dùng tiện ích [MCP Server Scanner](https://portswigger.net/bappstore/331a84edb4134705ad2ef25b90f626f2) trong Burp Suite Community hoặc Professional để khám phá tool, resource, resource template và prompt trên các server trong những lab này, và gửi yêu cầu sang Repeater. Nó hỗ trợ nhiều phiên bản giao thức MCP và nhiều phương thức xác thực. Ở bản Professional, bạn còn có thể quét tìm lỗ hổng.

---

## Lỗ hổng trong các MCP tool

Các MCP tool thường gọi đúng phần code backend mà chính website sử dụng. Nếu code đó có lỗ hổng, tool cũng có thể dính theo. Lập trình viên đôi khi cho rằng tham số của tool là an toàn vì chúng do một trợ lý AI sinh ra. Thực tế, kẻ tấn công có thể gửi bất kỳ giá trị nào hắn muốn.

Hãy kiểm thử mọi tham số tool với đúng những loại lỗ hổng kinh điển mà bạn sẽ tìm ở bất kỳ API nào khác, chẳng hạn **SQL injection**, **path traversal**, và **server-side request forgery (SSRF)**. Một tool thậm chí có thể phơi bày một truy vấn có lỗ hổng mà các trang của chính website không bao giờ chạm tới.

> **LAB — APPRENTICE:** [SQL injection in an MCP server tool](https://portswigger.net/web-security/mcp/lab-sql-injection-in-an-mcp-tool) · *Chưa giải*

Các tool tác động lên tài khoản người dùng cũng dễ dính **lỗ hổng kiểm soát truy cập (access control)**. Một sai lầm phổ biến là để tool nhận người dùng mục tiêu như một tham số, rồi tin vào tham số đó thay vì dựa trên danh tính đã được xác thực.

> **LAB — APPRENTICE:** [Broken access control in an MCP server tool](https://portswigger.net/web-security/mcp/lab-broken-access-control-in-an-mcp-tool) · *Chưa giải*

### Tool bị ẩn không phải là tool bị hạn chế

Nhiều MCP server cho phép quản trị viên giới hạn tool nào mà một người dùng hay client được phép dùng. Một lỗi phổ biến là chỉ áp dụng giới hạn này khi server trả lời `tools/list`. Server bỏ tool đó ra khỏi danh sách, nhưng **vẫn chạy nó** nếu một client gọi đích danh theo tên.

Đây chính là phiên bản MCP của việc giấu một liên kết admin trong giao diện người dùng mà vẫn để trang admin không được bảo vệ. Nếu bạn biết được tên của một tool bị ẩn — từ instructions của server, từ tài liệu, hay bằng cách đoán — hãy thử gọi nó trực tiếp.

> **LAB — APPRENTICE:** [MCP server hides tools without restricting them](https://portswigger.net/web-security/mcp/lab-mcp-server-hides-tools-without-restricting-them) · *Chưa giải*

---

## Vượt ra ngoài tool: resource, prompt, và thông tin server

Tool là bề mặt tấn công rõ ràng nhất, nhưng không phải là bề mặt duy nhất. Resource, prompt, và những thông tin mà server tiết lộ về chính nó cũng có thể dẫn tới lỗ hổng. Hãy để ý những vấn đề sau.

### Resources

Client đọc một resource bằng cách gửi URI của nó trong một yêu cầu `resources/read`. Server thường dựng URI resource từ **template**, chẳng hạn `file:///app/docs/{name}`, rồi để client điền vào. Sau đó server biến URI thành một đường dẫn tệp, một truy vấn cơ sở dữ liệu, hoặc một yêu cầu ra bên ngoài. Điều này khiến resource dễ dính đúng những lỗi xử lý đầu vào như tham số của tool.

Ví dụ, một server phục vụ các tệp tài liệu từ một template như trên có thể dính **[path traversal](https://portswigger.net/web-security/file-path-traversal)**:

```json
{"jsonrpc":"2.0","id":5,"method":"resources/read","params":{"uri":"file:///app/docs/../../../etc/passwd"}}
```

Khi kiểm thử resource, hãy thử:

- **Chuỗi path traversal** ở bất kỳ phần nào của URI ánh xạ sang đường dẫn tệp, kể cả các biến thể được URL-encode.
- **Các URI mà server không liệt kê.** Server thường đọc bất kỳ URI nào khớp với template, hoặc thậm chí bất kỳ URI nào.
- **Các lược đồ URI (scheme) khác.** Ví dụ, nếu server liệt kê resource `file://`, hãy thử một URI `http://`. Nếu server đi tải URI đó, điều này có thể dẫn tới SSRF hoặc cho phép bạn đọc tệp cục bộ.
- **Các URI trỏ tới dữ liệu của người dùng khác**, chẳng hạn một resource có chứa tên người dùng hay ID bản ghi. Những cái này có thể để lộ lỗ hổng kiểm soát truy cập.

### Prompts

Client lấy một prompt bằng cách gửi tên và tham số trong một yêu cầu `prompts/get`. Server chèn các tham số vào template rồi trả về kết quả, và trợ lý AI sẽ hành động dựa trên đó. Hãy để ý:

- **Prompt tiết lộ thông tin nhạy cảm**, chẳng hạn instructions nội bộ, tên tool, hoặc thông tin đăng nhập.
- **Tham số được server dùng theo những cách khác**, chẳng hạn để tra cứu dữ liệu. Những cái này có thể dính injection.
- **Tham số được server chèn vào prompt mà không kiểm soát.** Kẻ tấn công kiểm soát được chúng có thể **tiêm (inject) chỉ thị cho trợ lý AI**. Xem thêm tại [Web LLM attacks](https://portswigger.net/web-security/llm-attacks).

### Thông tin server

Tên, phiên bản, capabilities và instructions của server có thể cho biết nó chạy phần mềm gì và làm được gì. Hãy đối chiếu phiên bản với các lỗ hổng đã biết trong framework hoặc SDK của MCP. Đọc kỹ instructions để tìm những tham chiếu tới tool, resource, hay hành vi mà các danh sách không hiển thị.

---

## Lỗ hổng xác thực (Authentication) trong MCP server

Một MCP server cần biết mỗi yêu cầu đến từ người dùng nào, để quyết định người dùng đó được gọi những tool nào. Nếu server xác định danh tính người dùng sai, kẻ tấn công có thể gọi tool dưới tư cách một người dùng có nhiều đặc quyền hơn.

### Xác thực "fail open" (mặc định cho qua khi lỗi)

Một số MCP server chấp nhận nhiều loại thông tin đăng nhập. Ví dụ, một server có thể vừa chấp nhận API key của chính nó, vừa chấp nhận OAuth token cấp cho một dịch vụ khác. Nếu server không thể xác thực một token mà lại **lùi về một danh tính mặc định** thay vì từ chối yêu cầu, thì đó là lỗi **fail open**.

Để kiểm thử, hãy gửi ba yêu cầu: một không kèm token, một kèm token hợp lệ, và một kèm token **đúng định dạng nhưng không hợp lệ**. So sánh các phản hồi. Một server từ chối yêu cầu thiếu token nhưng lại chấp nhận token không hợp lệ là dấu hiệu mạnh của lỗi này.

> **LAB — PRACTITIONER:** [MCP server authentication fails open](https://portswigger.net/web-security/mcp/lab-mcp-server-authentication-fails-open) · *Chưa giải*

### Session ID bị dùng để xác thực

Các phiên bản đặc tả có dùng `Mcp-Session-Id` quy định rằng server **không được** dùng session để xác thực. Dù vậy, một số server chỉ kiểm tra token của người dùng trong lúc `initialize`, rồi sau đó chỉ tin vào mỗi header `Mcp-Session-Id` cho mọi yêu cầu tiếp theo.

Nếu server sinh ra các session ID **dễ đoán**, chẳng hạn các số tuần tự, bạn có thể đoán được session ID của người dùng khác. Khi đó bạn có thể hành động dưới tư cách người dùng ấy mà không cần biết token của họ.

> **LAB — PRACTITIONER:** [MCP session ID used for authentication](https://portswigger.net/web-security/mcp/lab-mcp-session-id-used-for-authentication) · *Chưa giải*

---

## Lỗ hổng OAuth trong MCP server

**Dynamic client registration** cho phép bất kỳ ai cũng đăng ký một OAuth client mới với authorization server. Điều này tiện cho các MCP client, nhưng đồng nghĩa authorization server không thể tin bất cứ điều gì client tự khai về bản thân, kể cả tên và các redirect URI của nó.

Hãy để ý:

- **Việc đăng ký chấp nhận bất kỳ redirect URI nào.** Các MCP client trên desktop thường chỉ cần redirect URI dạng loopback, chẳng hạn `http://127.0.0.1`. Nếu server chấp nhận một redirect URI trên một domain mà bạn kiểm soát, nó có thể gửi authorization code cho bạn.
- **Consent (sự đồng ý) được server ghi nhớ theo tên client** hoặc theo một thuộc tính khác do kẻ tấn công kiểm soát. Nếu một người dùng đã phê duyệt một client đáng tin cậy, thì một client độc hại mang **cùng tên** có thể bỏ qua màn hình đồng ý. Đây là một dạng của bài toán **"confused deputy"**.
- **Redirect URI mà server không kiểm tra khớp chính xác** tại authorization endpoint.

Bạn có thể kết hợp những điểm yếu này để **đánh cắp authorization code của nạn nhân**. Ví dụ, bạn đăng ký một client mang tên của một client đáng tin cậy, kèm một redirect URI mà bạn kiểm soát. Nếu server ghi nhớ consent theo tên client, nó có thể đối xử với client của bạn như một client mà nạn nhân đã phê duyệt. Khi nạn nhân truy cập liên kết authorization của bạn, server bỏ qua bước đồng ý và gửi code tới redirect URI của bạn.

**Proof Key for Code Exchange (PKCE)** giúp bảo vệ authorization code khỏi bị chặn bắt. Client tạo ra một giá trị bí mật gọi là **code verifier** và gửi kèm một **code challenge** tương ứng trong yêu cầu authorization. Khi đổi authorization code lấy token, client cung cấp verifier. Authorization server kiểm tra xem nó có khớp với challenge hay không.

PKCE **không** ngăn được cuộc tấn công này, vì chính bạn là người khởi tạo luồng và tự chọn code verifier. Một khi đã nhận được authorization code của nạn nhân, bạn chỉ việc cung cấp verifier để đổi nó lấy access token.

> **LAB — EXPERT:** [MCP OAuth account takeover via dynamic client registration](https://portswigger.net/web-security/mcp/lab-mcp-oauth-account-takeover-via-dynamic-client-registration) · *Chưa giải*

**Đọc thêm:** [OAuth 2.0 authentication vulnerabilities](https://portswigger.net/web-security/oauth).

---

## Phòng chống lỗ hổng MCP server

Bạn có thể phòng chống phần lớn lỗ hổng MCP server bằng các biện pháp sau:

- **Coi mọi tool, resource và prompt của MCP như một API endpoint công khai.** Xác thực và tham số hóa (parameterize) các tham số của chúng giống như với mọi đầu vào khác của người dùng.
- **Suy ra danh tính người dùng từ token đã xác thực**, tuyệt đối không từ tham số tool hay URI resource.
- **Thực thi kiểm soát truy cập ngay khi tool được gọi hoặc resource được đọc**, chứ không chỉ khi chúng được liệt kê.
- **Ánh xạ URI resource tới một allowlist (danh sách cho phép)** gồm các tệp hoặc bản ghi cụ thể. Đừng truyền thẳng chúng vào hệ thống tệp hay vào một HTTP client.
- **Từ chối mọi yêu cầu có token không thể xác thực.** Tuyệt đối không lùi về một danh tính mặc định hay danh tính dịch vụ.
- **Xác thực mọi yêu cầu.** Nếu dùng session ID, chỉ coi chúng là định danh phiên, sinh chúng bằng một bộ sinh số ngẫu nhiên an toàn, và ràng buộc chúng với người dùng đã tạo ra chúng.
- **Hạn chế các redirect URI** mà các client đăng ký động được phép dùng, và khớp chúng chính xác tại authorization endpoint.
- **Ghi nhận và kiểm tra consent theo client ID**, chứ không theo tên hay một giá trị khác do client tự chọn.