# Invoice Processing System

სისტემა ავტომატურად ამუშავებს ელექტრონული ფოსტით მიღებულ PDF ინვოისებს, ახდენს მონაცემების ამოღებას, ვალიდაციას და შენახვას მონაცემთა ბაზაში.  

არქიტექტურა დაფუძნებულია **event-driven + asynchronous processing** მოდელზე, რაც უზრუნველყოფს scalability-სა და fault tolerance-ს.

## Architecture Overview

<img width="1980" height="1110" alt="schema" src="https://github.com/user-attachments/assets/8fd5c21a-dc1e-4805-ab3b-9938915c400c" />

```text
Email Worker → Object Storage (MinIO/S3) → Queue (RabbitMQ) → Processing (ETL) → MongoDB
Email Worker — იღებს ინვოისებს
Object Storage — ინახავს PDF-ს
Queue — ასინქრონული დამუშავება
Processing (ETL) — parsing + validation + mapping
MongoDB — საბოლოო მონაცემები
```


## ავტომატური მიღება (Email Integration)

სისტემა უკავშირდება ფოსტას და ავტომატურად ამუშავებს შემოსულ ინვოისებს.

### კავშირის მეთოდები

- **IMAP** (polling რეჟიმში)
- **Microsoft Graph API** (polling ან webhook)

## როგორ ამოვიცნობთ ინვოისის წერილებს

მხოლოდ Subject-ის გამოყენება არასაკმარისია, რადგან:
- Subject შეიძლება შეიცვალოს
- სხვადასხვა მომწოდებელი იყენებს განსხვავებულ ფორმატს
- შეიძლება იყოს სპამი ან სხვა ტიპის attachment

ამიტომ სისტემა იყენებს **multi-layer filtering მიდგომას**.

###  Filtering სტრატეგია

#### 1. Subject-based filtering (basic layer)

```text
"invoice", "bill", "payment", "receipt"
```
#### 2. Attachment-based filtering (ძირითადი კრიტერიუმი)

- აქვს attachment?
- attachment არის PDF?
- MIME type: `application/pdf`
  
#### 3. Sender-based filtering

- whitelist (ცნობილი მომწოდებლები)
- domain filtering (მაგ. `@vendor.com`)

#### 5. Metadata / Heuristics

- attachment filename (`invoice_*.pdf`)
- email body შეიცავს თანხას ან ნომერს
- multiple attachments → prioritize PDF

---

### მუშაობის პროცესი

Email Worker ასრულებს შემდეგ ნაბიჯებს:

1. უკავშირდება mailbox-ს  
2. ამოწმებს ახალ წერილებს  
3. ფილტრავს წერილებს:
   - აქვს attachment?
   - attachment არის PDF?

---

### PDF დამუშავება

თუ წერილი აკმაყოფილებს პირობებს:

- ინახავს PDF ფაილს **Object Storage-ში** (MinIO / S3)
- აგზავნის event-ს **RabbitMQ Queue-ში**

---

### Event Message

```json
{
  "objectKey": "invoices/2026/05/invoice_123.pdf",
  "fileName": "invoice_123.pdf",
  "receivedAt": "2026-05-05T10:00:00Z"
}
```
## მონაცემების მიღება (PDF Parsing)

Processing Service იღებს message-ს Queue-დან და იწყებს ETL პროცესს.

---

### 1. PDF ტიპის დადგენა

სისტემა განსაზღვრავს PDF-ის ტიპს:

- **Text-based PDF**
- **Scanned (image-based) PDF**

---

### 2. Extraction Strategy

#### Text-based PDF

გამოიყენება:

- PdfPig / iText7
- Regex / rule-based parsing
---

#### Scanned PDF

გამოიყენება:

- OCR (Tesseract / AWS Textract)
- AI (Claude / GPT)

```text
OCR → raw text → AI → structured JSON
```

---

### Hybrid Strategy

```text
Text Parser → confidence check → fallback to AI
```

AI გამოიყენება მხოლოდ მაშინ, როცა:

- parsing ვერ გამოვიდა
- PDF არის სკანირებული
- ფორმატი უცნობია

---

## ETL პროცესი

1. Load PDF (MinIO-დან)
2. Detect PDF type
3. Extract data (Text / OCR + AI)
4. Normalize → Invoice DTO
5. Validate
6. Persist
7. Logging

---

## ვალიდაცია და შეცდომების კონტროლი

### ფინანსური ვალიდაცია

```csharp
if (subtotal + tax != total)
    throw ValidationException;
```

### დუბლიკატები

```csharp
if (db.exists(invoiceNumber))
    mark as duplicate;
```

---

### დამატებითი წესები

- required fields (invoiceNumber, total, date)
- currency consistency
- date parsing

---

## მონაცემთა შენახვა (MongoDB)

### Invoices Collection

```json
{
  "invoiceNumber": "INV-3337",
  "supplierName": "Demo Company",
  "date": "2026-05-05",
  "total": 93.50,
  "tax": 8.50,
  "items": [],
  "sourceFile": "objectKey",
  "status": "valid"
}
```

---

### FailedInvoices Collection

```json
{
  "objectKey": "...",
  "errorType": "PARSE_FAILED",
  "rawText": "...",
  "createdAt": "..."
}
```

---

## ლოგირება და მონიტორინგი

სისტემა იყენებს:

- Structured logging (Serilog)
- Failed ინვოისების ცალკე კოლექცია
- Metrics:
  - processed ინვოისები
  - failed რაოდენობა
  - AI usage %

---

## Queue (RabbitMQ)

Queue უზრუნველყოფს:

- async processing
- scalability
- fault tolerance

### Flow

```text
Email Worker → RabbitMQ → Processing Workers
```

### Scaling

```text
Queue
  ↓
Worker 1
Worker 2
Worker 3
```

---

## ტექნოლოგიური სტეკი

| Layer       | Tech                     |
|-------------|---------------------------|
| Backend     | .NET 10 LTS               |
| Email       | IMAP / Microsoft Graph    |
| Storage     | MinIO / AWS S3            |
| Queue       | RabbitMQ                  |
| PDF Parsing | PdfPig / iText7           |
| OCR         | Tesseract / AWS Textract  |
| AI          | Claude / GPT              |
| Database    | MongoDB                   |
| Logging     | Serilog                   |

---

## 🧪 კოდის ნიმუში (C# — PDF Parsing + Validation)

ქვემოთ წარმოდგენილია simplified მაგრამ production-style მაგალითი, რომელიც აჩვენებს:

- PDF ტიპის დადგენას  
- Text-based parsing  
- AI fallback parsing  
- Validation  
- სრული orchestration flow  

---

### 1. PDF ტექსტის ამოცნობა

```csharp
using UglyToad.PdfPig;

public static bool IsTextExtractable(string pdfPath, int minChars = 50)
{
    using var doc = PdfDocument.Open(pdfPath);
    var text = string.Concat(doc.GetPages().Select(p => p.Text));
    return text.Length >= minChars;
}
```

---

### 2A. Text-based PDF Parsing (PdfPig)

```csharp
public class TextPdfParser
{
    private static readonly TimeSpan RegexTimeout = TimeSpan.FromMilliseconds(200);

    private static readonly Regex InvoiceNumberRegex = new(
        @"Invoice\s*#?\s*(\S+)",
        RegexOptions.Compiled | RegexOptions.CultureInvariant,
        RegexTimeout
    );

    private static readonly Regex InvoiceDateRegex = new(
        @"Date[:\s]+(\d{1,2}[\/\-]\d{1,2}[\/\-]\d{2,4})",
        RegexOptions.Compiled | RegexOptions.CultureInvariant,
        RegexTimeout
    );

    private static readonly Regex VendorRegex = new(
        @"From:\s*(.+)",
        RegexOptions.Compiled | RegexOptions.CultureInvariant,
        RegexTimeout
    );

    private static readonly Regex TotalRegex = new(
        @"Total[:\s]+\$?([\d,]+\.\d{2})",
        RegexOptions.Compiled | RegexOptions.CultureInvariant,
        RegexTimeout
    );

    public InvoiceDto ParseTextPdf(string pdfPath)
    {
        using var doc = PdfDocument.Open(pdfPath);
        var text = string.Concat(doc.GetPages().Select(p => p.Text));

        try
        {
            return new InvoiceDto
            {
                InvoiceNumber = Extract(InvoiceNumberRegex, text),
                InvoiceDate   = DateTime.Parse(Extract(InvoiceDateRegex, text)),
                Vendor        = Extract(VendorRegex, text).Trim(),
                Total         = decimal.Parse(Extract(TotalRegex, text))
            };
        }
        catch (RegexMatchTimeoutException ex)
        {
            throw new Exception("Regex timeout during PDF parsing", ex);
        }
    }

    private static string Extract(Regex regex, string text)
    {
        var match = regex.Match(text);

        if (!match.Success || match.Groups.Count < 2)
            throw new Exception($"Pattern not found: {regex}");

        return match.Groups[1].Value;
    }
}
```

---

### 2B. Scanned / Flattened PDF → Vision AI

```csharp
using Ghostscript.NET.Rasterizer;

public async Task<InvoiceDto> ParseFlattenedPdfAsync(string pdfPath)
{
    byte[] imageBytes = RasterizePage(pdfPath, pageNumber: 1, dpi: 200);
    string base64 = Convert.ToBase64String(imageBytes);

    var client = new HttpClient();
    client.DefaultRequestHeaders.Add("x-api-key", Environment.GetEnvironmentVariable("ANY API KEY"));
    client.DefaultRequestHeaders.Add("AI VERSION", "YYYY");

    var payload = new
    {
        model = "MODEL",
        max_tokens = 1024,
        messages = new[]
        {
            new
            {
                role = "user",
                content = new object[]
                {
                    new { type = "image", source = new { type = "base64", media_type = "image/png", data = base64 } },
                    new { type = "text", text = "Extract invoice data as JSON (invoice_number, vendor_name, totals, items...)" }
                }
            }
        }
    };

    var response = await client.PostAsync(
        "AI URL",
        new StringContent(JsonSerializer.Serialize(payload), Encoding.UTF8, "application/json"));

    var result = await response.Content.ReadFromJsonAsync<ClaudeResponse>();
    var json = result.Content[0].Text;

    return JsonSerializer.Deserialize<InvoiceDto>(json);
}
```

---

### 3. Validation

```csharp
public record ValidationResult(bool IsValid, List<string> Errors);

public ValidationResult Validate(InvoiceDto dto, AppDbContext db)
{
    var errors = new List<string>();

    var calcTotal = dto.LineItems.Sum(i => i.Subtotal) + dto.Tax;
    if (Math.Abs(calcTotal - dto.Total) > 0.01m)
        errors.Add($"Total mismatch: {calcTotal} ≠ {dto.Total}");

    bool isDuplicate = db.Invoices.Any(i =>
        i.InvoiceNumber == dto.InvoiceNumber &&
        i.VendorName == dto.VendorName);

    if (isDuplicate)
        errors.Add($"Duplicate invoice: {dto.InvoiceNumber}");

    return new ValidationResult(!errors.Any(), errors);
}
```

---

### 4. Orchestrator (Processing Flow)

```csharp
public class InvoiceProcessor
{
    public async Task ProcessAsync(string pdfPath)
    {
        InvoiceDto dto;
        string parseMethod;

        if (IsTextExtractable(pdfPath))
        {
            dto = ParseTextPdf(pdfPath);
            parseMethod = "PdfPig";
        }
        else
        {
            dto = await ParseFlattenedPdfAsync(pdfPath);
            parseMethod = "AI Method";
        }

        var validation = Validate(dto, db);

        if (!validation.IsValid)
        {
            await db.FailedInvoices.AddAsync(new FailedInvoice
            {
                PdfPath = pdfPath,
                Errors = string.Join("; ", validation.Errors),
                ParseMethod = parseMethod
            });
        }
        else
        {
            await db.Invoices.AddAsync(dto.ToEntity(parseMethod));
        }

        await db.SaveChangesAsync();
    }
}
```

---

## მთავარი იდეა

- **Text parsing** გამოიყენება სწრაფი და deterministic extraction-ისთვის  
- **AI fallback** გამოიყენება რთული/უცნობი ფორმატებისთვის  
- **Validation layer** უზრუნველყოფს მონაცემების სისწორეს  
- **Orchestrator** აერთიანებს მთელ პროცესს ერთ flow-ში  

---

##  დასკვნა

ეს მიდგომა აერთიანებს:

- performance (Text parsing)  
- flexibility (AI fallback)  
- correctness (validation rules)  

რაც იდეალურია რეალურ production სისტემისთვის
