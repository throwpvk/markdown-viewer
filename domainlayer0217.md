---


---

<h1 id="🎓-domain-layer---complete-learning-guide">🎓 Domain Layer - Complete Learning Guide</h1>
<h2 id="hướng-dẫn-toàn-diện-từ-senior-backend-coach">Hướng dẫn toàn diện từ Senior Backend Coach</h2>
<blockquote>
<p><strong>Mục tiêu</strong>: Hiểu sâu, hiểu đúng về Domain Layer trong Clean Architecture<br>
<strong>Đối tượng</strong>: Developer muốn master Domain-Driven Design (DDD)<br>
<strong>Thời lượng học</strong>: 2-3 giờ đọc kỹ và thực hành</p>
</blockquote>
<hr>
<h2 id="📚-mục-lục">📚 Mục lục</h2>
<ol>
<li><a href="#1-domain-layer-l%C3%A0-g%C3%AC">Domain Layer là gì? Tại sao quan trọng?</a></li>
<li><a href="#2-ki%E1%BA%BFn-tr%C3%BAc-t%E1%BB%95ng-quan">Kiến trúc tổng quan của KotobaOS Domain</a></li>
<li><a href="#3-baseentity">BaseEntity - Nền tảng của mọi Entity</a></li>
<li><a href="#4-ph%C3%A2n-t%C3%ADch-domain-modules">Phân tích từng Domain Module</a>
<ul>
<li><a href="#41-user-management-domain">User Management</a></li>
<li><a href="#42-content-management-domain">Content Management</a></li>
<li><a href="#43-ai-processing-domain">AI Processing</a></li>
<li><a href="#44-system--audit-domain">System &amp; Audit</a></li>
</ul>
</li>
<li><a href="#5-domain-events">Domain Events - Event-Driven Architecture</a></li>
<li><a href="#6-value-objects">Value Objects - Khi nào cần?</a></li>
<li><a href="#7-t%C6%B0-duy-thi%E1%BA%BFt-k%E1%BA%BF-entity-m%E1%BB%9Bi">Tư duy thiết kế Entity mới</a></li>
<li><a href="#8-b%C6%B0%E1%BB%9Bc-ti%E1%BA%BFp-theo---application-layer">Bước tiếp theo - Application Layer</a></li>
<li><a href="#9-b%C6%B0%E1%BB%9Bc-ti%E1%BA%BFp-theo---infrastructure-layer">Bước tiếp theo - Infrastructure Layer</a></li>
<li><a href="#10-best-practices-checklist">Best Practices Checklist</a></li>
</ol>
<hr>
<h2 id="domain-layer-là-gì">1. Domain Layer là gì?</h2>
<h3 id="định-nghĩa">1.1. Định nghĩa</h3>
<p><strong>Domain Layer</strong> là trái tim của ứng dụng - nơi chứa <strong>business logic thuần túy</strong>, không phụ thuộc vào:</p>
<ul>
<li>Framework (<a href="http://ASP.NET">ASP.NET</a>, Entity Framework,…)</li>
<li>Database (SQL Server, PostgreSQL,…)</li>
<li>External services (APIs, Cloud services,…)</li>
<li>UI/Presentation</li>
</ul>
<h3 id="tại-sao-quan-trọng">1.2. Tại sao quan trọng?</h3>
<h4 id="lý-do-1-business-logic-tập-trung"><strong>Lý do 1: Business Logic tập trung</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ❌ BAD - Logic rải rác trong Controller</span>
<span class="token keyword">public</span> IActionResult <span class="token function">PublishContent</span><span class="token punctuation">(</span>Guid id<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">var</span> content <span class="token operator">=</span> _db<span class="token punctuation">.</span>Contents<span class="token punctuation">.</span><span class="token function">Find</span><span class="token punctuation">(</span>id<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>content<span class="token punctuation">.</span>Sentences<span class="token punctuation">.</span>Count <span class="token operator">==</span> <span class="token number">0</span><span class="token punctuation">)</span>
        <span class="token keyword">return</span> <span class="token function">BadRequest</span><span class="token punctuation">(</span><span class="token string">"No sentences"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span><span class="token function">CheckAllTasksCompleted</span><span class="token punctuation">(</span>content<span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">return</span> <span class="token function">BadRequest</span><span class="token punctuation">(</span><span class="token string">"Tasks not completed"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    content<span class="token punctuation">.</span>Status <span class="token operator">=</span> ContentStatus<span class="token punctuation">.</span>Published<span class="token punctuation">;</span>
    _db<span class="token punctuation">.</span><span class="token function">SaveChanges</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">return</span> <span class="token function">Ok</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// ✅ GOOD - Logic nằm trong Domain Entity</span>
<span class="token keyword">public</span> IActionResult <span class="token function">PublishContent</span><span class="token punctuation">(</span>Guid id<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">var</span> content <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetByIdAsync</span><span class="token punctuation">(</span>id<span class="token punctuation">)</span><span class="token punctuation">;</span>
    content<span class="token punctuation">.</span><span class="token function">MarkAsPublished</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Business logic ở đây!</span>
    <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">SaveAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">return</span> <span class="token function">Ok</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Trong Entity:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">MarkAsPublished</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token comment">// Tất cả validation và business rules ở đây</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>Sentences<span class="token punctuation">.</span><span class="token function">Any</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"Cannot publish content without sentences."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token keyword">var</span> allCoreTasksCompleted <span class="token operator">=</span> CoreTasks<span class="token punctuation">.</span><span class="token function">All</span><span class="token punctuation">(</span>task <span class="token operator">=</span><span class="token operator">&gt;</span> 
        <span class="token function">GetTaskStatus</span><span class="token punctuation">(</span>task<span class="token punctuation">)</span> <span class="token operator">==</span> AiJobStatus<span class="token punctuation">.</span>Completed<span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>allCoreTasksCompleted<span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"All core AI tasks must be completed before publishing."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    Status <span class="token operator">=</span> ContentStatus<span class="token punctuation">.</span>Published<span class="token punctuation">;</span>
    PublishedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    
    <span class="token function">AddDomainEvent</span><span class="token punctuation">(</span><span class="token keyword">new</span> <span class="token class-name">ContentPublishedEvent</span><span class="token punctuation">(</span>Id<span class="token punctuation">,</span> Title<span class="token punctuation">,</span> PublishedAt<span class="token punctuation">.</span>Value<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Lợi ích:</strong></p>
<ul>
<li>Business logic <strong>không bao giờ bị duplicate</strong></li>
<li>Dễ test (chỉ cần test entity, không cần mock database)</li>
<li>Dễ maintain (muốn thay đổi rule publish? Chỉ sửa 1 chỗ)</li>
</ul>
<h4 id="lý-do-2-encapsulation---bảo-vệ-dữ-liệu"><strong>Lý do 2: Encapsulation - Bảo vệ dữ liệu</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ❌ BAD - Public setters = Ai cũng có thể phá</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">User</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Email <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> UserRole Role <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// Ở đâu đó trong code:</span>
user<span class="token punctuation">.</span>Role <span class="token operator">=</span> UserRole<span class="token punctuation">.</span>Admin<span class="token punctuation">;</span> <span class="token comment">// Nguy hiểm! Không có validation!</span>

<span class="token comment">// ✅ GOOD - Controlled access</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">User</span> <span class="token punctuation">:</span> BaseEntity
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Email <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> UserRole Role <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">UpdateRole</span><span class="token punctuation">(</span>UserRole newRole<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token comment">// Chỉ Admin mới được đổi role (logic ở Service layer)</span>
        <span class="token comment">// Nhưng validation vẫn ở đây</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>Enum<span class="token punctuation">.</span><span class="token function">IsDefined</span><span class="token punctuation">(</span><span class="token keyword">typeof</span><span class="token punctuation">(</span>UserRole<span class="token punctuation">)</span><span class="token punctuation">,</span> newRole<span class="token punctuation">)</span><span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Invalid user role."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        Role <span class="token operator">=</span> newRole<span class="token punctuation">;</span>
        UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h4 id="lý-do-3-testability"><strong>Lý do 3: Testability</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token punctuation">[</span>Fact<span class="token punctuation">]</span>
<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">MarkAsPublished_WithoutSentences_ShouldThrowException</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token comment">// Arrange</span>
    <span class="token keyword">var</span> content <span class="token operator">=</span> ContentInfo<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span><span class="token string">"Test Content"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token comment">// Act &amp; Assert</span>
    Assert<span class="token punctuation">.</span><span class="token generic-method function">Throws<span class="token punctuation">&lt;</span>InvalidOperationException<span class="token punctuation">&gt;</span></span><span class="token punctuation">(</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=</span><span class="token operator">&gt;</span> 
        content<span class="token punctuation">.</span><span class="token function">MarkAsPublished</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// Không cần:</span>
<span class="token comment">// - Mock database</span>
<span class="token comment">// - Mock HTTP context</span>
<span class="token comment">// - Mock external services</span>
<span class="token comment">// Chỉ test thuần logic!</span>
</code></pre>
<hr>
<h2 id="kiến-trúc-tổng-quan">2. Kiến trúc tổng quan</h2>
<h3 id="cấu-trúc-thư-mục">2.1. Cấu trúc thư mục</h3>
<pre><code>KotobaOS.Domain/
├── Common/
│   └── Result.cs                    # Result pattern cho error handling
│
├── Enums/
│   ├── AiJobStatus.cs
│   ├── AiTaskType.cs
│   ├── AuditAction.cs
│   ├── AuthProvider.cs
│   ├── ContentModuleType.cs
│   ├── ContentStatus.cs
│   ├── ContentTier.cs
│   ├── ExamSection.cs
│   ├── ItemLearningStatus.cs
│   ├── JlptLevel.cs
│   ├── MediaPlatform.cs
│   ├── PaymentProvider.cs
│   ├── PaymentStatus.cs
│   ├── QuizType.cs
│   ├── SessionType.cs
│   ├── SubtitleType.cs
│   ├── SubscriptionType.cs
│   ├── UserContentInteractionType.cs
│   ├── UserRole.cs
│   ├── UserStatus.cs
│   └── WordRelationType.cs
│
├── Entities/
│   ├── BaseEntity.cs               # Base class cho tất cả entities
│   │
│   ├── User/                       # User Management Module
│   │   ├── User.cs
│   │   ├── UserProfile.cs
│   │   ├── UserAuth.cs
│   │   ├── RefreshToken.cs
│   │   ├── UserContentInteraction.cs
│   │   ├── UserContentProgress.cs
│   │   ├── UserSubscription.cs
│   │   ├── UserLoginHistory.cs
│   │   └── UserVerificationToken.cs
│   │
│   ├── Content/                    # Content Management Module
│   │   ├── ContentInfo.cs
│   │   ├── ContentSentence.cs
│   │   ├── ContentSection.cs
│   │   ├── ContentStatistics.cs
│   │   ├── ContentTag.cs
│   │   └── ContentTagMapping.cs
│   │
│   ├── Ai/                        # AI Processing Module
│   │   ├── AiProvider.cs
│   │   ├── AiModel.cs
│   │   ├── AiApiKey.cs
│   │   ├── AiPrompt.cs
│   │   ├── AiTaskConfig.cs
│   │   └── AiJobExecution.cs
│   │
│   ├── AuditLog.cs                # Cross-cutting concern
│   └── SystemConfiguration.cs     # System-wide settings
│
└── Events/
    ├── DomainEvent.cs              # Base event
    ├── ContentEvents.cs
    ├── UserEvents.cs
    └── AiEvents.cs
</code></pre>
<h3 id="mối-quan-hệ-giữa-các-module">2.2. Mối quan hệ giữa các Module</h3>
<pre><code>┌─────────────────────────────────────────────────────────────┐
│                      DOMAIN LAYER                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐      ┌──────────────┐                   │
│  │    User      │◄────►│   Content    │                   │
│  │  Management  │      │  Management  │                   │
│  └──────┬───────┘      └──────┬───────┘                   │
│         │                     │                            │
│         │    ┌────────────────┘                           │
│         │    │                                             │
│         ▼    ▼                                             │
│  ┌──────────────┐                                         │
│  │      AI      │                                         │
│  │  Processing  │                                         │
│  └──────────────┘                                         │
│                                                             │
│  ┌──────────────────────────────────────┐                 │
│  │  Cross-cutting: Audit, Config, Events│                 │
│  └──────────────────────────────────────┘                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
</code></pre>
<p><strong>Giải thích:</strong></p>
<ul>
<li><strong>User</strong> tương tác với <strong>Content</strong> (view, like, save, progress)</li>
<li><strong>Content</strong> được xử lý bởi <strong>AI</strong> (translation, notes, etc.)</li>
<li><strong>Audit Log</strong> track tất cả actions</li>
<li><strong>Domain Events</strong> notify các module khác</li>
</ul>
<hr>
<h2 id="baseentity">3. BaseEntity</h2>
<h3 id="tại-sao-cần-baseentity">3.1. Tại sao cần BaseEntity?</h3>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">abstract</span> <span class="token keyword">class</span> <span class="token class-name">BaseEntity</span>
<span class="token punctuation">{</span>
    <span class="token keyword">private</span> <span class="token keyword">readonly</span> List<span class="token operator">&lt;</span>IDomainEvent<span class="token operator">&gt;</span> _domainEvents <span class="token operator">=</span> <span class="token keyword">new</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token keyword">protected</span> <span class="token function">BaseEntity</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span> <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> Guid Id <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> Guid<span class="token punctuation">.</span><span class="token function">NewGuid</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> DateTime CreatedAt <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    <span class="token keyword">public</span> DateTime<span class="token operator">?</span> UpdatedAt <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">bool</span> IsDeleted <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token keyword">false</span><span class="token punctuation">;</span>

    <span class="token keyword">public</span> IReadOnlyCollection<span class="token operator">&lt;</span>IDomainEvent<span class="token operator">&gt;</span> DomainEvents <span class="token operator">=</span><span class="token operator">&gt;</span> _domainEvents<span class="token punctuation">.</span><span class="token function">AsReadOnly</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token keyword">protected</span> <span class="token keyword">void</span> <span class="token function">AddDomainEvent</span><span class="token punctuation">(</span>IDomainEvent domainEvent<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        _domainEvents<span class="token punctuation">.</span><span class="token function">Add</span><span class="token punctuation">(</span>domainEvent<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">ClearDomainEvents</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        _domainEvents<span class="token punctuation">.</span><span class="token function">Clear</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">MarkAsDeleted</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        IsDeleted <span class="token operator">=</span> <span class="token keyword">true</span><span class="token punctuation">;</span>
        UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">Restore</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        IsDeleted <span class="token operator">=</span> <span class="token keyword">false</span><span class="token punctuation">;</span>
        UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="phân-tích-từng-thành-phần">3.2. Phân tích từng thành phần</h3>
<h4 id="id-guid"><strong>3.2.1. Id (Guid)</strong></h4>
<p><strong>Tại sao dùng Guid thay vì int?</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ❌ BAD - Auto-increment int</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">User</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span> Id <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token comment">// 1, 2, 3, 4...</span>
<span class="token punctuation">}</span>

<span class="token comment">// Vấn đề:</span>
<span class="token comment">// 1. Dễ đoán ID: /api/users/1, /api/users/2 (security risk)</span>
<span class="token comment">// 2. Khó distributed: Server 1 tạo ID 1, Server 2 cũng tạo ID 1 (conflict!)</span>
<span class="token comment">// 3. Phải đợi database generate ID</span>

<span class="token comment">// ✅ GOOD - Guid</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">User</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> Guid Id <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> Guid<span class="token punctuation">.</span><span class="token function">NewGuid</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// f47ac10b-58cc-4372-a567-0e02b2c3d479</span>
<span class="token punctuation">}</span>

<span class="token comment">// Lợi ích:</span>
<span class="token comment">// 1. Unique globally (2 servers tạo cùng lúc không conflict)</span>
<span class="token comment">// 2. Không đoán được (security tốt hơn)</span>
<span class="token comment">// 3. Generate ngay khi tạo object (không cần database)</span>
</code></pre>
<p><strong>Ví dụ thực tế:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">var</span> content1 <span class="token operator">=</span> ContentInfo<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span><span class="token string">"Title 1"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">var</span> content2 <span class="token operator">=</span> ContentInfo<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span><span class="token string">"Title 2"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

Console<span class="token punctuation">.</span><span class="token function">WriteLine</span><span class="token punctuation">(</span>content1<span class="token punctuation">.</span>Id<span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// 3f2504e0-4f89-11d3-9a0c-0305e82c3301</span>
Console<span class="token punctuation">.</span><span class="token function">WriteLine</span><span class="token punctuation">(</span>content2<span class="token punctuation">.</span>Id<span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// 6ba7b810-9dad-11d1-80b4-00c04fd430c8</span>

<span class="token comment">// ID đã có NGAY, chưa cần save vào database!</span>
</code></pre>
<h4 id="createdat--updatedat"><strong>3.2.2. CreatedAt &amp; UpdatedAt</strong></h4>
<p><strong>Tại sao cần?</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Audit trail: Ai làm gì, khi nào?</span>
<span class="token keyword">var</span> content <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetByIdAsync</span><span class="token punctuation">(</span>id<span class="token punctuation">)</span><span class="token punctuation">;</span>

Console<span class="token punctuation">.</span><span class="token function">WriteLine</span><span class="token punctuation">(</span>$<span class="token string">"Content tạo lúc: {content.CreatedAt}"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
Console<span class="token punctuation">.</span><span class="token function">WriteLine</span><span class="token punctuation">(</span>$<span class="token string">"Sửa lần cuối: {content.UpdatedAt}"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Business logic dựa vào thời gian:</span>
<span class="token keyword">if</span> <span class="token punctuation">(</span>content<span class="token punctuation">.</span>CreatedAt <span class="token operator">&lt;</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">.</span><span class="token function">AddDays</span><span class="token punctuation">(</span><span class="token operator">-</span><span class="token number">30</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token comment">// Content cũ hơn 30 ngày</span>
    content<span class="token punctuation">.</span><span class="token function">Archive</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Pattern: Tự động update UpdatedAt</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">UpdateTitle</span><span class="token punctuation">(</span><span class="token keyword">string</span> title<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    Title <span class="token operator">=</span> title<span class="token punctuation">;</span>
    UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span> <span class="token comment">// ← Luôn luôn update!</span>
<span class="token punctuation">}</span>
</code></pre>
<h4 id="isdeleted-soft-delete"><strong>3.2.3. IsDeleted (Soft Delete)</strong></h4>
<p><strong>Tại sao không xóa thật (Hard Delete)?</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ❌ HARD DELETE</span>
_db<span class="token punctuation">.</span>Contents<span class="token punctuation">.</span><span class="token function">Remove</span><span class="token punctuation">(</span>content<span class="token punctuation">)</span><span class="token punctuation">;</span>
_db<span class="token punctuation">.</span><span class="token function">SaveChanges</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token comment">// → Mất vĩnh viễn! Không thể khôi phục!</span>

<span class="token comment">// ✅ SOFT DELETE</span>
content<span class="token punctuation">.</span><span class="token function">MarkAsDeleted</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
_db<span class="token punctuation">.</span><span class="token function">SaveChanges</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token comment">// → Vẫn còn trong DB, chỉ đánh dấu IsDeleted = true</span>
</code></pre>
<p><strong>Lợi ích:</strong></p>
<ol>
<li><strong>Khôi phục được</strong>: User xóa nhầm? Restore lại!</li>
<li><strong>Audit trail</strong>: Vẫn biết content đã tồn tại</li>
<li><strong>Referential integrity</strong>: Relationships không bị broken</li>
<li><strong>Legal compliance</strong>: Một số quy định yêu cầu giữ data</li>
</ol>
<p><strong>Sử dụng:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Query: Chỉ lấy content chưa xóa</span>
<span class="token keyword">var</span> contents <span class="token operator">=</span> <span class="token keyword">await</span> _repository
    <span class="token punctuation">.</span><span class="token function">GetAllAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">Where</span><span class="token punctuation">(</span>c <span class="token operator">=</span><span class="token operator">&gt;</span> <span class="token operator">!</span>c<span class="token punctuation">.</span>IsDeleted<span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">ToListAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Restore</span>
content<span class="token punctuation">.</span><span class="token function">Restore</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h4 id="domain-events"><strong>3.2.4. Domain Events</strong></h4>
<p><strong>Tại sao cần?</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Khi publish content, cần làm nhiều thứ:</span>
content<span class="token punctuation">.</span><span class="token function">MarkAsPublished</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Cần:</span>
<span class="token comment">// 1. Gửi notification cho subscribers</span>
<span class="token comment">// 2. Update statistics</span>
<span class="token comment">// 3. Index vào search engine</span>
<span class="token comment">// 4. Clear cache</span>
<span class="token comment">// 5. Log audit</span>

<span class="token comment">// ❌ BAD - Làm tất cả trong 1 method</span>
<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">MarkAsPublished</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    Status <span class="token operator">=</span> ContentStatus<span class="token punctuation">.</span>Published<span class="token punctuation">;</span>
    _notificationService<span class="token punctuation">.</span><span class="token function">SendToSubscribers</span><span class="token punctuation">(</span>Id<span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// ← Dependency!</span>
    _statisticsService<span class="token punctuation">.</span><span class="token function">Update</span><span class="token punctuation">(</span>Id<span class="token punctuation">)</span><span class="token punctuation">;</span>
    _searchService<span class="token punctuation">.</span><span class="token function">Index</span><span class="token punctuation">(</span><span class="token keyword">this</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    _cache<span class="token punctuation">.</span><span class="token function">Clear</span><span class="token punctuation">(</span>$<span class="token string">"content:{Id}"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    _auditLog<span class="token punctuation">.</span><span class="token function">Log</span><span class="token punctuation">(</span><span class="token string">"Published"</span><span class="token punctuation">,</span> Id<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// ✅ GOOD - Raise event, để người khác xử lý</span>
<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">MarkAsPublished</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    Status <span class="token operator">=</span> ContentStatus<span class="token punctuation">.</span>Published<span class="token punctuation">;</span>
    PublishedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    
    <span class="token comment">// Chỉ raise event!</span>
    <span class="token function">AddDomainEvent</span><span class="token punctuation">(</span><span class="token keyword">new</span> <span class="token class-name">ContentPublishedEvent</span><span class="token punctuation">(</span>Id<span class="token punctuation">,</span> Title<span class="token punctuation">,</span> PublishedAt<span class="token punctuation">.</span>Value<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Sẽ xử lý ở Application Layer:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Application Layer - Event Handler</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">ContentPublishedEventHandler</span> 
    <span class="token punctuation">:</span> INotificationHandler<span class="token operator">&lt;</span>ContentPublishedEvent<span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">async</span> Task <span class="token function">Handle</span><span class="token punctuation">(</span>ContentPublishedEvent evt<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">await</span> _notificationService<span class="token punctuation">.</span><span class="token function">SendToSubscribers</span><span class="token punctuation">(</span>evt<span class="token punctuation">.</span>ContentId<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">await</span> _statisticsService<span class="token punctuation">.</span><span class="token function">Update</span><span class="token punctuation">(</span>evt<span class="token punctuation">.</span>ContentId<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">await</span> _searchService<span class="token punctuation">.</span><span class="token function">Index</span><span class="token punctuation">(</span>evt<span class="token punctuation">.</span>ContentId<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token comment">// ...</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<h2 id="phân-tích-domain-modules">4. Phân tích Domain Modules</h2>
<h2 id="user-management-domain">4.1. User Management Domain</h2>
<h3 id="user---aggregate-root">4.1.1. User - Aggregate Root</h3>
<p><strong>Tại sao User là Aggregate Root?</strong></p>
<pre><code>User (Aggregate Root)
├── UserProfile (chỉ access qua User)
├── UserAuth (chỉ access qua User)
├── RefreshToken (chỉ access qua User)
├── UserContentInteraction (chỉ access qua User)
└── UserContentProgress (chỉ access qua User)
</code></pre>
<p><strong>Aggregate Root</strong> nghĩa là:</p>
<ul>
<li>Entry point duy nhất để access entities bên trong</li>
<li>Đảm bảo consistency boundary</li>
<li>Quản lý lifecycle của child entities</li>
</ul>
<p><strong>Ví dụ:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ❌ BAD - Bypass aggregate root</span>
<span class="token keyword">var</span> profile <span class="token operator">=</span> <span class="token keyword">await</span> _profileRepository<span class="token punctuation">.</span><span class="token function">GetById</span><span class="token punctuation">(</span>profileId<span class="token punctuation">)</span><span class="token punctuation">;</span>
profile<span class="token punctuation">.</span>FirstName <span class="token operator">=</span> <span class="token string">"John"</span><span class="token punctuation">;</span> <span class="token comment">// Ai cũng có thể đổi!</span>

<span class="token comment">// ✅ GOOD - Thông qua aggregate root</span>
<span class="token keyword">var</span> user <span class="token operator">=</span> <span class="token keyword">await</span> _userRepository<span class="token punctuation">.</span><span class="token function">GetById</span><span class="token punctuation">(</span>userId<span class="token punctuation">)</span><span class="token punctuation">;</span>
user<span class="token punctuation">.</span>Profile<span class="token punctuation">.</span><span class="token function">UpdatePersonalInfo</span><span class="token punctuation">(</span><span class="token string">"John"</span><span class="token punctuation">,</span> <span class="token string">"Doe"</span><span class="token punctuation">,</span> <span class="token punctuation">.</span><span class="token punctuation">.</span><span class="token punctuation">.</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token comment">// → User kiểm soát mọi thay đổi</span>
</code></pre>
<h3 id="user-entity---phân-tích-chi-tiết">4.1.2. User Entity - Phân tích chi tiết</h3>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">User</span> <span class="token punctuation">:</span> BaseEntity
<span class="token punctuation">{</span>
    <span class="token keyword">private</span> <span class="token function">User</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span> <span class="token punctuation">}</span> <span class="token comment">// ← Private constructor: Chỉ tạo qua Factory method</span>

    <span class="token keyword">public</span> <span class="token keyword">string</span> Email <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token keyword">string</span><span class="token punctuation">.</span>Empty<span class="token punctuation">;</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span><span class="token operator">?</span> DisplayName <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span><span class="token operator">?</span> AvatarUrl <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> UserRole Role <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> UserRole<span class="token punctuation">.</span>Free<span class="token punctuation">;</span>
    <span class="token keyword">public</span> UserStatus Status <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> UserStatus<span class="token punctuation">.</span>PendingVerification<span class="token punctuation">;</span>
    
    <span class="token keyword">public</span> DateTime<span class="token operator">?</span> RoleExpiresAt <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> DateTime<span class="token operator">?</span> LastLoginAt <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> DateTime<span class="token operator">?</span> EmailVerifiedAt <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Collections với private setter</span>
    <span class="token keyword">public</span> UserProfile<span class="token operator">?</span> Profile <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> List<span class="token operator">&lt;</span>UserAuth<span class="token operator">&gt;</span> Authentications <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token punctuation">[</span><span class="token punctuation">]</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> List<span class="token operator">&lt;</span>RefreshToken<span class="token operator">&gt;</span> RefreshTokens <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token punctuation">[</span><span class="token punctuation">]</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> List<span class="token operator">&lt;</span>UserContentInteraction<span class="token operator">&gt;</span> ContentInteractions <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token punctuation">[</span><span class="token punctuation">]</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> List<span class="token operator">&lt;</span>UserContentProgress<span class="token operator">&gt;</span> ContentProgresses <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token punctuation">[</span><span class="token punctuation">]</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<h4 id="factory-method-pattern"><strong>Factory Method Pattern</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">static</span> User <span class="token function">Create</span><span class="token punctuation">(</span>
    <span class="token keyword">string</span> email<span class="token punctuation">,</span>
    <span class="token keyword">string</span><span class="token operator">?</span> displayName <span class="token operator">=</span> <span class="token keyword">null</span><span class="token punctuation">,</span>
    <span class="token keyword">string</span><span class="token operator">?</span> avatarUrl <span class="token operator">=</span> <span class="token keyword">null</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token comment">// Validation</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token keyword">string</span><span class="token punctuation">.</span><span class="token function">IsNullOrWhiteSpace</span><span class="token punctuation">(</span>email<span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Email is required."</span><span class="token punctuation">,</span> <span class="token function">nameof</span><span class="token punctuation">(</span>email<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span><span class="token function">IsValidEmail</span><span class="token punctuation">(</span>email<span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Invalid email format."</span><span class="token punctuation">,</span> <span class="token function">nameof</span><span class="token punctuation">(</span>email<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token comment">// Tạo object ở valid state</span>
    <span class="token keyword">return</span> <span class="token keyword">new</span> <span class="token class-name">User</span>
    <span class="token punctuation">{</span>
        Email <span class="token operator">=</span> email<span class="token punctuation">.</span><span class="token function">ToLowerInvariant</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">Trim</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
        DisplayName <span class="token operator">=</span> displayName<span class="token operator">?</span><span class="token punctuation">.</span><span class="token function">Trim</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
        AvatarUrl <span class="token operator">=</span> avatarUrl<span class="token operator">?</span><span class="token punctuation">.</span><span class="token function">Trim</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
        <span class="token comment">// Status = PendingVerification (default)</span>
    <span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Tại sao không dùng constructor public?</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ❌ BAD</span>
<span class="token keyword">var</span> user <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">User</span> 
<span class="token punctuation">{</span> 
    Email <span class="token operator">=</span> <span class="token string">"INVALID"</span><span class="token punctuation">,</span>  <span class="token comment">// Không có validation!</span>
    Status <span class="token operator">=</span> UserStatus<span class="token punctuation">.</span>Active <span class="token comment">// Trạng thái sai!</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token comment">// ✅ GOOD</span>
<span class="token keyword">var</span> user <span class="token operator">=</span> User<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span><span class="token string">"test@example.com"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token comment">// → Luôn ở valid state</span>
<span class="token comment">// → Email đã lowercase, trim</span>
<span class="token comment">// → Status = PendingVerification (đúng business rule)</span>
</code></pre>
<h4 id="encapsulation-với-private-setters"><strong>Encapsulation với Private Setters</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">string</span> Email <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token comment">// ← Chỉ đọc được, không set trực tiếp</span>

<span class="token comment">// Muốn đổi email? Phải qua method:</span>
<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">UpdateEmail</span><span class="token punctuation">(</span><span class="token keyword">string</span> newEmail<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>EmailVerifiedAt<span class="token punctuation">.</span>HasValue<span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"Cannot change verified email."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span><span class="token function">IsValidEmail</span><span class="token punctuation">(</span>newEmail<span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Invalid email format."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    Email <span class="token operator">=</span> newEmail<span class="token punctuation">.</span><span class="token function">ToLowerInvariant</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    EmailVerifiedAt <span class="token operator">=</span> <span class="token keyword">null</span><span class="token punctuation">;</span> <span class="token comment">// Reset verification</span>
    UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<h4 id="business-logic-methods"><strong>Business Logic Methods</strong></h4>
<p><strong>1. VerifyEmail()</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">VerifyEmail</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token comment">// Guard clause</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>EmailVerifiedAt<span class="token punctuation">.</span>HasValue<span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"Email already verified."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    EmailVerifiedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    Status <span class="token operator">=</span> UserStatus<span class="token punctuation">.</span>Active<span class="token punctuation">;</span> <span class="token comment">// ← Business rule: Verified = Active</span>
    UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Tại sao cần method này?</strong></p>
<ul>
<li><strong>Encapsulation</strong>: Logic verify ở 1 chỗ</li>
<li><strong>Business rule</strong>: Verified → Auto active</li>
<li><strong>Validation</strong>: Không verify 2 lần</li>
<li><strong>Audit</strong>: UpdatedAt tự động update</li>
</ul>
<p><strong>2. UpdateRole()</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">UpdateRole</span><span class="token punctuation">(</span>UserRole newRole<span class="token punctuation">,</span> DateTime<span class="token operator">?</span> expiresAt <span class="token operator">=</span> <span class="token keyword">null</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>Enum<span class="token punctuation">.</span><span class="token function">IsDefined</span><span class="token punctuation">(</span><span class="token keyword">typeof</span><span class="token punctuation">(</span>UserRole<span class="token punctuation">)</span><span class="token punctuation">,</span> newRole<span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Invalid user role."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token comment">// Business rule: Paid roles cần expiration date</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>newRole <span class="token operator">&gt;</span> UserRole<span class="token punctuation">.</span>Free <span class="token operator">&amp;&amp;</span> newRole <span class="token operator">&lt;=</span> UserRole<span class="token punctuation">.</span>Trial <span class="token operator">&amp;&amp;</span> <span class="token operator">!</span>expiresAt<span class="token punctuation">.</span>HasValue<span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Expiration date is required for paid roles."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    Role <span class="token operator">=</span> newRole<span class="token punctuation">;</span>
    RoleExpiresAt <span class="token operator">=</span> expiresAt<span class="token punctuation">;</span>
    UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>3. CanAccessContent() - Business Logic</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">bool</span> <span class="token function">CanAccessContent</span><span class="token punctuation">(</span>ContentTier contentTier<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token comment">// Rule 1: Role expired → Chỉ xem Free</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token function">IsRoleExpired</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">return</span> contentTier <span class="token operator">==</span> ContentTier<span class="token punctuation">.</span>Free<span class="token punctuation">;</span>

    <span class="token comment">// Rule 2: Check role permission</span>
    <span class="token keyword">return</span> Role <span class="token keyword">switch</span>
    <span class="token punctuation">{</span>
        UserRole<span class="token punctuation">.</span>Free <span class="token operator">=</span><span class="token operator">&gt;</span> contentTier <span class="token operator">==</span> ContentTier<span class="token punctuation">.</span>Free<span class="token punctuation">,</span>
        UserRole<span class="token punctuation">.</span>Premium or UserRole<span class="token punctuation">.</span>Trial <span class="token operator">=</span><span class="token operator">&gt;</span> contentTier <span class="token operator">&lt;=</span> ContentTier<span class="token punctuation">.</span>Premium<span class="token punctuation">,</span>
        UserRole<span class="token punctuation">.</span>Vip or UserRole<span class="token punctuation">.</span>Teacher or UserRole<span class="token punctuation">.</span>Admin or UserRole<span class="token punctuation">.</span>Owner <span class="token operator">=</span><span class="token operator">&gt;</span> <span class="token keyword">true</span><span class="token punctuation">,</span>
        _ <span class="token operator">=</span><span class="token operator">&gt;</span> <span class="token keyword">false</span>
    <span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Sử dụng:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Ở Controller/Service</span>
<span class="token keyword">var</span> content <span class="token operator">=</span> <span class="token keyword">await</span> _contentRepository<span class="token punctuation">.</span><span class="token function">GetByIdAsync</span><span class="token punctuation">(</span>contentId<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">var</span> user <span class="token operator">=</span> <span class="token keyword">await</span> _userRepository<span class="token punctuation">.</span><span class="token function">GetCurrentUser</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>user<span class="token punctuation">.</span><span class="token function">CanAccessContent</span><span class="token punctuation">(</span>content<span class="token punctuation">.</span>Tier<span class="token punctuation">)</span><span class="token punctuation">)</span>
    <span class="token keyword">return</span> <span class="token function">Forbid</span><span class="token punctuation">(</span><span class="token string">"Upgrade to access this content"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">return</span> <span class="token function">Ok</span><span class="token punctuation">(</span>content<span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h3 id="userauth---multiple-authentication-providers">4.1.3. UserAuth - Multiple Authentication Providers</h3>
<p><strong>Tại sao tách riêng UserAuth?</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token function">User</span> <span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">)</span> <span class="token operator">--</span><span class="token operator">--</span><span class="token operator">&lt;</span> <span class="token punctuation">(</span><span class="token number">0</span><span class="token punctuation">.</span><span class="token punctuation">.</span><span class="token operator">*</span><span class="token punctuation">)</span> UserAuth

<span class="token comment">// Một user có thể có nhiều methods đăng nhập:</span>
user<span class="token punctuation">.</span>Authentications<span class="token punctuation">.</span><span class="token function">Add</span><span class="token punctuation">(</span>UserAuth<span class="token punctuation">.</span><span class="token function">CreateLocal</span><span class="token punctuation">(</span>userId<span class="token punctuation">,</span> hash<span class="token punctuation">,</span> salt<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
user<span class="token punctuation">.</span>Authentications<span class="token punctuation">.</span><span class="token function">Add</span><span class="token punctuation">(</span>UserAuth<span class="token punctuation">.</span><span class="token function">CreateOAuth</span><span class="token punctuation">(</span>userId<span class="token punctuation">,</span> AuthProvider<span class="token punctuation">.</span>Google<span class="token punctuation">,</span> <span class="token punctuation">.</span><span class="token punctuation">.</span><span class="token punctuation">.</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p><strong>2 Factory Methods:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// 1. Local Authentication (Email + Password)</span>
<span class="token keyword">public</span> <span class="token keyword">static</span> UserAuth <span class="token function">CreateLocal</span><span class="token punctuation">(</span>
    Guid userId<span class="token punctuation">,</span>
    <span class="token keyword">string</span> passwordHash<span class="token punctuation">,</span>
    <span class="token keyword">string</span> passwordSalt<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">return</span> <span class="token keyword">new</span> <span class="token class-name">UserAuth</span>
    <span class="token punctuation">{</span>
        UserId <span class="token operator">=</span> userId<span class="token punctuation">,</span>
        Provider <span class="token operator">=</span> AuthProvider<span class="token punctuation">.</span>Local<span class="token punctuation">,</span>
        PasswordHash <span class="token operator">=</span> passwordHash<span class="token punctuation">,</span>
        PasswordSalt <span class="token operator">=</span> passwordSalt<span class="token punctuation">,</span>
        LastPasswordChangedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow
    <span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// 2. OAuth Authentication (Google, Facebook, etc.)</span>
<span class="token keyword">public</span> <span class="token keyword">static</span> UserAuth <span class="token function">CreateOAuth</span><span class="token punctuation">(</span>
    Guid userId<span class="token punctuation">,</span>
    AuthProvider provider<span class="token punctuation">,</span>
    <span class="token keyword">string</span> providerUserId<span class="token punctuation">,</span>
    <span class="token keyword">string</span> providerEmail<span class="token punctuation">,</span>
    <span class="token keyword">string</span><span class="token operator">?</span> accessToken <span class="token operator">=</span> <span class="token keyword">null</span><span class="token punctuation">,</span>
    <span class="token keyword">string</span><span class="token operator">?</span> refreshToken <span class="token operator">=</span> <span class="token keyword">null</span><span class="token punctuation">,</span>
    DateTime<span class="token operator">?</span> tokenExpiresAt <span class="token operator">=</span> <span class="token keyword">null</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">return</span> <span class="token keyword">new</span> <span class="token class-name">UserAuth</span>
    <span class="token punctuation">{</span>
        UserId <span class="token operator">=</span> userId<span class="token punctuation">,</span>
        Provider <span class="token operator">=</span> provider<span class="token punctuation">,</span>
        ProviderUserId <span class="token operator">=</span> providerUserId<span class="token punctuation">,</span>
        ProviderEmail <span class="token operator">=</span> providerEmail<span class="token punctuation">.</span><span class="token function">ToLowerInvariant</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
        ProviderAccessToken <span class="token operator">=</span> accessToken<span class="token punctuation">,</span>
        ProviderRefreshToken <span class="token operator">=</span> refreshToken<span class="token punctuation">,</span>
        ProviderTokenExpiresAt <span class="token operator">=</span> tokenExpiresAt
    <span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Security Features:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// 1. Failed login attempts tracking</span>
<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">RecordFailedLogin</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    FailedLoginAttempts<span class="token operator">++</span><span class="token punctuation">;</span>
    
    <span class="token keyword">if</span> <span class="token punctuation">(</span>FailedLoginAttempts <span class="token operator">&gt;=</span> <span class="token number">5</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        LockedUntil <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">.</span><span class="token function">AddMinutes</span><span class="token punctuation">(</span><span class="token number">30</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Auto-lock</span>
    <span class="token punctuation">}</span>
    
    UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// 2. Check if locked</span>
<span class="token keyword">public</span> <span class="token keyword">bool</span> <span class="token function">IsLocked</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">return</span> LockedUntil<span class="token punctuation">.</span>HasValue <span class="token operator">&amp;&amp;</span> LockedUntil<span class="token punctuation">.</span>Value <span class="token operator">&gt;</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// Sử dụng:</span>
<span class="token keyword">var</span> auth <span class="token operator">=</span> user<span class="token punctuation">.</span>Authentications<span class="token punctuation">.</span><span class="token function">First</span><span class="token punctuation">(</span>a <span class="token operator">=</span><span class="token operator">&gt;</span> a<span class="token punctuation">.</span>Provider <span class="token operator">==</span> AuthProvider<span class="token punctuation">.</span>Local<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">if</span> <span class="token punctuation">(</span>auth<span class="token punctuation">.</span><span class="token function">IsLocked</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
    <span class="token keyword">return</span> <span class="token function">Unauthorized</span><span class="token punctuation">(</span><span class="token string">"Account locked. Try again later."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span><span class="token function">VerifyPassword</span><span class="token punctuation">(</span>password<span class="token punctuation">,</span> auth<span class="token punctuation">.</span>PasswordHash<span class="token punctuation">)</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    auth<span class="token punctuation">.</span><span class="token function">RecordFailedLogin</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">return</span> <span class="token function">Unauthorized</span><span class="token punctuation">(</span><span class="token string">"Invalid password"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

auth<span class="token punctuation">.</span><span class="token function">RecordSuccessfulLogin</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Reset failed attempts</span>
</code></pre>
<h3 id="userprofile---detailed-user-info">4.1.4. UserProfile - Detailed User Info</h3>
<p><strong>Tại sao tách riêng?</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// User: Core authentication info (luôn load)</span>
<span class="token comment">// UserProfile: Extended info (load khi cần)</span>

<span class="token keyword">var</span> user <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetByIdAsync</span><span class="token punctuation">(</span>userId<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token comment">// → Lightweight, không có profile data</span>

<span class="token keyword">var</span> user <span class="token operator">=</span> <span class="token keyword">await</span> _repository
    <span class="token punctuation">.</span><span class="token function">GetByIdAsync</span><span class="token punctuation">(</span>userId<span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">Include</span><span class="token punctuation">(</span>u <span class="token operator">=</span><span class="token operator">&gt;</span> u<span class="token punctuation">.</span>Profile<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token comment">// → Load cả profile khi cần</span>
</code></pre>
<p><strong>Learning Progress Tracking:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">RecordStudySession</span><span class="token punctuation">(</span><span class="token keyword">int</span> minutes<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>minutes <span class="token operator">&lt;=</span> <span class="token number">0</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Study minutes must be positive."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token keyword">var</span> today <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">.</span>Date<span class="token punctuation">;</span>
    
    <span class="token comment">// Business logic: Tính consecutive days</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>LastStudyDate<span class="token punctuation">.</span>HasValue <span class="token operator">&amp;&amp;</span> LastStudyDate<span class="token punctuation">.</span>Value<span class="token punctuation">.</span>Date <span class="token operator">==</span> today<span class="token punctuation">.</span><span class="token function">AddDays</span><span class="token punctuation">(</span><span class="token operator">-</span><span class="token number">1</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        ConsecutiveDays<span class="token operator">++</span><span class="token punctuation">;</span> <span class="token comment">// Học liên tục</span>
    <span class="token punctuation">}</span>
    <span class="token keyword">else</span> <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>LastStudyDate<span class="token punctuation">.</span>HasValue <span class="token operator">||</span> LastStudyDate<span class="token punctuation">.</span>Value<span class="token punctuation">.</span>Date <span class="token operator">!=</span> today<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        ConsecutiveDays <span class="token operator">=</span> <span class="token number">1</span><span class="token punctuation">;</span> <span class="token comment">// Reset streak</span>
    <span class="token punctuation">}</span>

    TotalStudyMinutes <span class="token operator">+</span><span class="token operator">=</span> minutes<span class="token punctuation">;</span>
    LastStudyDate <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Gamification:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Ở UI, hiển thị:</span>
<span class="token keyword">var</span> profile <span class="token operator">=</span> user<span class="token punctuation">.</span>Profile<span class="token punctuation">;</span>
Console<span class="token punctuation">.</span><span class="token function">WriteLine</span><span class="token punctuation">(</span>$<span class="token string">"🔥 Streak: {profile.ConsecutiveDays} days"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
Console<span class="token punctuation">.</span><span class="token function">WriteLine</span><span class="token punctuation">(</span>$<span class="token string">"📚 Total study: {profile.TotalStudyMinutes / 60} hours"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
Console<span class="token punctuation">.</span><span class="token function">WriteLine</span><span class="token punctuation">(</span>$<span class="token string">"🎯 Daily goal: {profile.DailyGoalMinutes} minutes"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h3 id="usercontentprogress---videocontent-progress">4.1.5. UserContentProgress - Video/Content Progress</h3>
<p><strong>Bài toán thực tế:</strong></p>
<pre><code>User đang xem video:
- Xem đến phút thứ 5:30 (330 giây)
- Tắt trình duyệt
- Mở lại → Tiếp tục từ 5:30
</code></pre>
<p><strong>Solution:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">UserContentProgress</span> <span class="token punctuation">:</span> BaseEntity
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> Guid UserId <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> Guid ContentInfoId <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> <span class="token keyword">int</span> CurrentSecond <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span> <span class="token comment">// ← 330</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span> TotalSeconds <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>   <span class="token comment">// ← 600 (10 phút)</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span> CompletionPercentage <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span> <span class="token comment">// ← 55%</span>
    
    <span class="token keyword">public</span> DateTime LastWatchedAt <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> DateTime<span class="token operator">?</span> CompletedAt <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span> ViewCount <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Auto-complete logic:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">UpdateProgress</span><span class="token punctuation">(</span><span class="token keyword">int</span> currentSecond<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>currentSecond <span class="token operator">&lt;</span> <span class="token number">0</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Current second cannot be negative."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token keyword">if</span> <span class="token punctuation">(</span>currentSecond <span class="token operator">&gt;</span> TotalSeconds <span class="token operator">&amp;&amp;</span> TotalSeconds <span class="token operator">&gt;</span> <span class="token number">0</span><span class="token punctuation">)</span>
        currentSecond <span class="token operator">=</span> TotalSeconds<span class="token punctuation">;</span>

    CurrentSecond <span class="token operator">=</span> currentSecond<span class="token punctuation">;</span>
    LastWatchedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    
    <span class="token function">CalculateCompletionPercentage</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token function">CheckIfCompleted</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// ← Auto-complete nếu &gt;= 95%</span>
    UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token keyword">private</span> <span class="token keyword">void</span> <span class="token function">CheckIfCompleted</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>CompletionPercentage <span class="token operator">&gt;=</span> <span class="token number">95</span> <span class="token operator">&amp;&amp;</span> <span class="token operator">!</span>CompletedAt<span class="token punctuation">.</span>HasValue<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        CompletedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span> <span class="token comment">// ← Tự động mark completed</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Tại sao 95% chứ không phải 100%?</strong></p>
<ul>
<li>User có thể skip credits cuối video</li>
<li>Tránh bug khi video duration không chính xác</li>
<li>UX tốt hơn (không bắt phải xem hết 100%)</li>
</ul>
<hr>
<h2 id="content-management-domain">4.2. Content Management Domain</h2>
<h3 id="contentinfo---aggregate-root">4.2.1. ContentInfo - Aggregate Root</h3>
<p><strong>Content workflow:</strong></p>
<pre><code>Draft → Processing → Published → Archived
  ↓                      ↓
Failed ←---------------→ Published
</code></pre>
<p><strong>Tại sao cần State Machine?</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ❌ BAD - Không kiểm soát state transition</span>
content<span class="token punctuation">.</span>Status <span class="token operator">=</span> ContentStatus<span class="token punctuation">.</span>Published<span class="token punctuation">;</span> <span class="token comment">// Ai cũng có thể đổi!</span>

<span class="token comment">// ✅ GOOD - Controlled state transitions</span>
<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">StartProcessing</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>Status <span class="token operator">!=</span> ContentStatus<span class="token punctuation">.</span>Draft <span class="token operator">&amp;&amp;</span> Status <span class="token operator">!=</span> ContentStatus<span class="token punctuation">.</span>Failed<span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span>$<span class="token string">"Cannot start processing from {Status}"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>Sentences<span class="token punctuation">.</span><span class="token function">Any</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"Cannot process without sentences"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    Status <span class="token operator">=</span> ContentStatus<span class="token punctuation">.</span>Processing<span class="token punctuation">;</span>
    <span class="token function">AddDomainEvent</span><span class="token punctuation">(</span><span class="token keyword">new</span> <span class="token class-name">ContentProcessingStartedEvent</span><span class="token punctuation">(</span>Id<span class="token punctuation">,</span> Sentences<span class="token punctuation">.</span>Count<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">MarkAsPublished</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>Status <span class="token operator">==</span> ContentStatus<span class="token punctuation">.</span>Published<span class="token punctuation">)</span>
        <span class="token keyword">return</span><span class="token punctuation">;</span> <span class="token comment">// Idempotent</span>
    
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>Sentences<span class="token punctuation">.</span><span class="token function">Any</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"Cannot publish without sentences"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token keyword">var</span> allCoreTasksCompleted <span class="token operator">=</span> CoreTasks<span class="token punctuation">.</span><span class="token function">All</span><span class="token punctuation">(</span>task <span class="token operator">=</span><span class="token operator">&gt;</span> 
        <span class="token function">GetTaskStatus</span><span class="token punctuation">(</span>task<span class="token punctuation">)</span> <span class="token operator">==</span> AiJobStatus<span class="token punctuation">.</span>Completed<span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>allCoreTasksCompleted<span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"All core tasks must be completed"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    Status <span class="token operator">=</span> ContentStatus<span class="token punctuation">.</span>Published<span class="token punctuation">;</span>
    PublishedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    <span class="token function">AddDomainEvent</span><span class="token punctuation">(</span><span class="token keyword">new</span> <span class="token class-name">ContentPublishedEvent</span><span class="token punctuation">(</span>Id<span class="token punctuation">,</span> Title<span class="token punctuation">,</span> PublishedAt<span class="token punctuation">.</span>Value<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Business Rules đã được enforce:</strong></p>
<ol>
<li>Chỉ Draft/Failed mới có thể StartProcessing</li>
<li>Phải có sentences mới process</li>
<li>Phải complete hết core AI tasks mới publish</li>
<li>Published thì mới có thể Archive</li>
</ol>
<h3 id="contentsentence---ai-processing-unit">4.2.2. ContentSentence - AI Processing Unit</h3>
<p><strong>Tại sao tách riêng sentence?</strong></p>
<pre><code>Content: "10-minute video"
└── 150 sentences
    ├── Sentence 0: "こんにちは" (0s - 2s)
    ├── Sentence 1: "今日は天気がいいですね" (2s - 5s)
    ├── ...
    └── Sentence 149: "さようなら" (598s - 600s)
</code></pre>
<p><strong>AI Processing cho mỗi sentence:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">ContentSentence</span> <span class="token punctuation">:</span> BaseEntity
<span class="token punctuation">{</span>
    <span class="token comment">// Input</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> RawText <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token keyword">string</span><span class="token punctuation">.</span>Empty<span class="token punctuation">;</span>
    
    <span class="token comment">// AI Outputs</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span><span class="token operator">?</span> Normalized <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span><span class="token operator">?</span> FuriganaHtml <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span><span class="token operator">?</span> TranslationVi <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span><span class="token operator">?</span> VocabularyNotesJson <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span><span class="token operator">?</span> GrammarNotesJson <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// AI Status tracking per task</span>
    <span class="token keyword">private</span> Dictionary<span class="token operator">&lt;</span>AiTaskType<span class="token punctuation">,</span> AiJobStatus<span class="token operator">&gt;</span> _aiStatuses <span class="token operator">=</span> <span class="token keyword">new</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Dedicated setter methods:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ❌ BAD</span>
sentence<span class="token punctuation">.</span>TranslationVi <span class="token operator">=</span> <span class="token string">"Xin chào"</span><span class="token punctuation">;</span>
sentence<span class="token punctuation">.</span><span class="token function">SetStatus</span><span class="token punctuation">(</span>AiTaskType<span class="token punctuation">.</span>Translation<span class="token punctuation">,</span> AiJobStatus<span class="token punctuation">.</span>Completed<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// ✅ GOOD - Atomic operation</span>
<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">SetTranslation</span><span class="token punctuation">(</span><span class="token keyword">string</span> translationVi<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token keyword">string</span><span class="token punctuation">.</span><span class="token function">IsNullOrWhiteSpace</span><span class="token punctuation">(</span>translationVi<span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Translation is required."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    TranslationVi <span class="token operator">=</span> translationVi<span class="token punctuation">.</span><span class="token function">Trim</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token function">MarkCompleted</span><span class="token punctuation">(</span>AiTaskType<span class="token punctuation">.</span>Translation<span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// ← Tự động mark completed</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Query methods cho AI status:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Service layer dễ query</span>
<span class="token keyword">var</span> pendingTranslations <span class="token operator">=</span> sentences
    <span class="token punctuation">.</span><span class="token function">Where</span><span class="token punctuation">(</span>s <span class="token operator">=</span><span class="token operator">&gt;</span> s<span class="token punctuation">.</span><span class="token function">IsTaskPending</span><span class="token punctuation">(</span>AiTaskType<span class="token punctuation">.</span>Translation<span class="token punctuation">)</span><span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">ToList</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">var</span> failedTasks <span class="token operator">=</span> sentence<span class="token punctuation">.</span><span class="token function">GetFailedTasks</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// [Translation, VocabularyNote]</span>

<span class="token keyword">if</span> <span class="token punctuation">(</span>sentence<span class="token punctuation">.</span><span class="token function">AreAllTasksCompleted</span><span class="token punctuation">(</span>CoreTasks<span class="token punctuation">)</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    content<span class="token punctuation">.</span><span class="token function">MarkAsPublished</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="contentsection---logical-grouping">4.2.3. ContentSection - Logical Grouping</h3>
<p><strong>Ví dụ thực tế:</strong></p>
<pre><code>Video: "JLPT N3 Grammar Lesson"
├── Section 0: "Introduction" (sentences 0-10)
├── Section 1: "ている form" (sentences 11-50)
├── Section 2: "たことがある form" (sentences 51-90)
└── Section 3: "Summary" (sentences 91-100)
</code></pre>
<p><strong>Overlap prevention:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">SetSections</span><span class="token punctuation">(</span>IEnumerable<span class="token operator">&lt;</span>ContentSection<span class="token operator">&gt;</span> sections<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">var</span> ordered <span class="token operator">=</span> sections<span class="token punctuation">.</span><span class="token function">OrderBy</span><span class="token punctuation">(</span>s <span class="token operator">=</span><span class="token operator">&gt;</span> s<span class="token punctuation">.</span>StartSentenceOrder<span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">ToList</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    <span class="token comment">// Validate no overlap</span>
    <span class="token keyword">for</span> <span class="token punctuation">(</span><span class="token keyword">int</span> i <span class="token operator">=</span> <span class="token number">1</span><span class="token punctuation">;</span> i <span class="token operator">&lt;</span> ordered<span class="token punctuation">.</span>Count<span class="token punctuation">;</span> i<span class="token operator">++</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span>ordered<span class="token punctuation">[</span>i<span class="token punctuation">]</span><span class="token punctuation">.</span>StartSentenceOrder <span class="token operator">&lt;=</span> ordered<span class="token punctuation">[</span>i <span class="token operator">-</span> <span class="token number">1</span><span class="token punctuation">]</span><span class="token punctuation">.</span>EndSentenceOrder<span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span>$<span class="token string">"Section {i} overlaps with {i-1}"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    Sections <span class="token operator">=</span> ordered<span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Query sentences by section:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">var</span> section <span class="token operator">=</span> content<span class="token punctuation">.</span>Sections<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span><span class="token punctuation">;</span> <span class="token comment">// "ている form"</span>
<span class="token keyword">var</span> sentences <span class="token operator">=</span> content<span class="token punctuation">.</span><span class="token function">GetSentencesOfSection</span><span class="token punctuation">(</span>section<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token comment">// → Sentences 11-50</span>
</code></pre>
<h3 id="contentstatistics---analytics">4.2.4. ContentStatistics - Analytics</h3>
<p><strong>Tại sao tách riêng?</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ContentInfo: Core content data (luôn load)</span>
<span class="token comment">// ContentStatistics: Analytics data (load khi cần analytics)</span>

<span class="token comment">// Query nhanh</span>
<span class="token keyword">var</span> popularContents <span class="token operator">=</span> <span class="token keyword">await</span> _repository
    <span class="token punctuation">.</span><span class="token function">GetAllAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">Include</span><span class="token punctuation">(</span>c <span class="token operator">=</span><span class="token operator">&gt;</span> c<span class="token punctuation">.</span>Statistics<span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">Where</span><span class="token punctuation">(</span>c <span class="token operator">=</span><span class="token operator">&gt;</span> c<span class="token punctuation">.</span>Statistics<span class="token punctuation">.</span>TotalViews <span class="token operator">&gt;</span> <span class="token number">1000</span><span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">OrderByDescending</span><span class="token punctuation">(</span>c <span class="token operator">=</span><span class="token operator">&gt;</span> c<span class="token punctuation">.</span>Statistics<span class="token punctuation">.</span>EngagementRate<span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">ToListAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p><strong>Auto-calculation:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">private</span> <span class="token keyword">void</span> <span class="token function">RecalculateEngagementRate</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>TotalViews <span class="token operator">==</span> <span class="token number">0</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        EngagementRate <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>
        <span class="token keyword">return</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">var</span> totalEngagements <span class="token operator">=</span> TotalLikes <span class="token operator">+</span> TotalSaves <span class="token operator">+</span> TotalShares<span class="token punctuation">;</span>
    EngagementRate <span class="token operator">=</span> <span class="token punctuation">(</span><span class="token keyword">decimal</span><span class="token punctuation">)</span>totalEngagements <span class="token operator">/</span> TotalViews <span class="token operator">*</span> <span class="token number">100</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">IncrementLikes</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    TotalLikes<span class="token operator">++</span><span class="token punctuation">;</span>
    <span class="token function">RecalculateEngagementRate</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// ← Tự động recalculate</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Time-based metrics:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">ResetDailyStats</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    ViewsToday <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>
    LastResetAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// Background job chạy mỗi ngày 00:00</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">DailyStatsResetJob</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">async</span> Task <span class="token function">Execute</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">var</span> allStats <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetAllStatistics</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">foreach</span> <span class="token punctuation">(</span><span class="token keyword">var</span> stat <span class="token keyword">in</span> allStats<span class="token punctuation">)</span>
        <span class="token punctuation">{</span>
            stat<span class="token punctuation">.</span><span class="token function">ResetDailyStats</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token punctuation">}</span>
        <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">SaveChanges</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="contenttag---flexible-categorization">4.2.5. ContentTag - Flexible Categorization</h3>
<p><strong>Tại sao cần Tags?</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Enum: Cố định, không flexible</span>
<span class="token keyword">public</span> <span class="token keyword">enum</span> ContentCategory
<span class="token punctuation">{</span>
    Grammar<span class="token punctuation">,</span>
    Vocabulary<span class="token punctuation">,</span>
    Listening<span class="token punctuation">,</span>
    Reading
<span class="token punctuation">}</span>

<span class="token comment">// Tag: Flexible, user-defined</span>
<span class="token keyword">var</span> tag1 <span class="token operator">=</span> ContentTag<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span><span class="token string">"N3 Grammar"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">var</span> tag2 <span class="token operator">=</span> ContentTag<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span><span class="token string">"Beginner Friendly"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">var</span> tag3 <span class="token operator">=</span> ContentTag<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span><span class="token string">"Anime Japanese"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

content<span class="token punctuation">.</span><span class="token function">AddTag</span><span class="token punctuation">(</span>tag1<span class="token punctuation">)</span><span class="token punctuation">;</span>
content<span class="token punctuation">.</span><span class="token function">AddTag</span><span class="token punctuation">(</span>tag2<span class="token punctuation">)</span><span class="token punctuation">;</span>
content<span class="token punctuation">.</span><span class="token function">AddTag</span><span class="token punctuation">(</span>tag3<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Query</span>
<span class="token keyword">var</span> beginnerContents <span class="token operator">=</span> <span class="token keyword">await</span> _repository
    <span class="token punctuation">.</span><span class="token function">GetAllAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">Where</span><span class="token punctuation">(</span>c <span class="token operator">=</span><span class="token operator">&gt;</span> c<span class="token punctuation">.</span>Tags<span class="token punctuation">.</span><span class="token function">Any</span><span class="token punctuation">(</span>t <span class="token operator">=</span><span class="token operator">&gt;</span> t<span class="token punctuation">.</span>Name <span class="token operator">==</span> <span class="token string">"Beginner Friendly"</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">ToListAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p><strong>Slug generation:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">private</span> <span class="token keyword">static</span> <span class="token keyword">string</span> <span class="token function">GenerateSlug</span><span class="token punctuation">(</span><span class="token keyword">string</span> name<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">var</span> slug <span class="token operator">=</span> name<span class="token punctuation">.</span><span class="token function">ToLowerInvariant</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
        <span class="token punctuation">.</span><span class="token function">Replace</span><span class="token punctuation">(</span><span class="token string">" "</span><span class="token punctuation">,</span> <span class="token string">"-"</span><span class="token punctuation">)</span>     <span class="token comment">// "N3 Grammar" → "n3-grammar"</span>
        <span class="token punctuation">.</span><span class="token function">Replace</span><span class="token punctuation">(</span><span class="token string">"_"</span><span class="token punctuation">,</span> <span class="token string">"-"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    slug <span class="token operator">=</span> Regex<span class="token punctuation">.</span><span class="token function">Replace</span><span class="token punctuation">(</span>slug<span class="token punctuation">,</span> <span class="token string">@"[^a-z0-9\-]"</span><span class="token punctuation">,</span> <span class="token string">""</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Remove special chars</span>
    slug <span class="token operator">=</span> Regex<span class="token punctuation">.</span><span class="token function">Replace</span><span class="token punctuation">(</span>slug<span class="token punctuation">,</span> <span class="token string">@"-+"</span><span class="token punctuation">,</span> <span class="token string">"-"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>          <span class="token comment">// "a--b" → "a-b"</span>
    slug <span class="token operator">=</span> slug<span class="token punctuation">.</span><span class="token function">Trim</span><span class="token punctuation">(</span><span class="token string">'-'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">return</span> slug<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// URL-friendly</span>
<span class="token comment">// /tags/n3-grammar</span>
<span class="token comment">// /tags/beginner-friendly</span>
</code></pre>
<hr>
<h2 id="ai-processing-domain">4.3. AI Processing Domain</h2>
<h3 id="aiprovider---provider-abstraction">4.3.1. AiProvider - Provider Abstraction</h3>
<p><strong>Bài toán:</strong></p>
<pre><code>Cần support nhiều AI providers:
- OpenAI (GPT-4, GPT-3.5)
- Anthropic (Claude)
- Google (Gemini)
- Local models (Llama)
</code></pre>
<p><strong>Design:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp">AiProvider
├── Code<span class="token punctuation">:</span> <span class="token string">"openai"</span>
├── BaseUrl<span class="token punctuation">:</span> <span class="token string">"https://api.openai.com/v1"</span>
├── Models<span class="token punctuation">:</span> <span class="token punctuation">[</span>gpt<span class="token number">-4</span><span class="token punctuation">,</span> gpt<span class="token number">-3.5</span><span class="token operator">-</span>turbo<span class="token punctuation">,</span> <span class="token punctuation">.</span><span class="token punctuation">.</span><span class="token punctuation">.</span><span class="token punctuation">]</span>
└── ApiKeys<span class="token punctuation">:</span> <span class="token punctuation">[</span>key1<span class="token punctuation">,</span> key2<span class="token punctuation">,</span> key3<span class="token punctuation">]</span>
</code></pre>
<p><strong>Load balancing:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> AiApiKey<span class="token operator">?</span> <span class="token function">GetRandomActiveApiKey</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">var</span> activeKeys <span class="token operator">=</span> <span class="token function">GetActiveApiKeys</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">ToList</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>activeKeys<span class="token punctuation">.</span><span class="token function">Any</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">return</span> <span class="token keyword">null</span><span class="token punctuation">;</span>

    <span class="token keyword">var</span> random <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">Random</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">return</span> activeKeys<span class="token punctuation">[</span>random<span class="token punctuation">.</span><span class="token function">Next</span><span class="token punctuation">(</span>activeKeys<span class="token punctuation">.</span>Count<span class="token punctuation">)</span><span class="token punctuation">]</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// Sử dụng:</span>
<span class="token keyword">var</span> provider <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetProviderByCode</span><span class="token punctuation">(</span><span class="token string">"openai"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">var</span> apiKey <span class="token operator">=</span> provider<span class="token punctuation">.</span><span class="token function">GetRandomActiveApiKey</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Round-robin</span>
</code></pre>
<p><strong>Health check:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">bool</span> <span class="token function">CanBeUsed</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=</span><span class="token operator">&gt;</span> 
    IsActive <span class="token operator">&amp;&amp;</span> <span class="token function">HasActiveApiKeys</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">&amp;&amp;</span> <span class="token function">HasActiveModels</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Service layer</span>
<span class="token keyword">var</span> availableProviders <span class="token operator">=</span> _providers
    <span class="token punctuation">.</span><span class="token function">Where</span><span class="token punctuation">(</span>p <span class="token operator">=</span><span class="token operator">&gt;</span> p<span class="token punctuation">.</span><span class="token function">CanBeUsed</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">OrderBy</span><span class="token punctuation">(</span>p <span class="token operator">=</span><span class="token operator">&gt;</span> p<span class="token punctuation">.</span>Priority<span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">ToList</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>availableProviders<span class="token punctuation">.</span><span class="token function">Any</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
    <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">Exception</span><span class="token punctuation">(</span><span class="token string">"No available AI providers"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h3 id="aimodel---model-configuration">4.3.2. AiModel - Model Configuration</h3>
<p><strong>Cost tracking:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">decimal</span><span class="token operator">?</span> <span class="token function">CalculateCost</span><span class="token punctuation">(</span><span class="token keyword">int</span> inputTokens<span class="token punctuation">,</span> <span class="token keyword">int</span> outputTokens<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span><span class="token function">HasCostInfo</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">return</span> <span class="token keyword">null</span><span class="token punctuation">;</span>

    <span class="token keyword">var</span> inputCost <span class="token operator">=</span> <span class="token punctuation">(</span>inputTokens <span class="token operator">/</span> 1000m<span class="token punctuation">)</span> <span class="token operator">*</span> CostPer1kInputTokens<span class="token punctuation">.</span>Value<span class="token punctuation">;</span>
    <span class="token keyword">var</span> outputCost <span class="token operator">=</span> <span class="token punctuation">(</span>outputTokens <span class="token operator">/</span> 1000m<span class="token punctuation">)</span> <span class="token operator">*</span> CostPer1kOutputTokens<span class="token punctuation">.</span>Value<span class="token punctuation">;</span>

    <span class="token keyword">return</span> inputCost <span class="token operator">+</span> outputCost<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// Sử dụng:</span>
<span class="token keyword">var</span> model <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetModelByCode</span><span class="token punctuation">(</span><span class="token string">"gpt-4"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">var</span> cost <span class="token operator">=</span> model<span class="token punctuation">.</span><span class="token function">CalculateCost</span><span class="token punctuation">(</span>
    inputTokens<span class="token punctuation">:</span> <span class="token number">1500</span><span class="token punctuation">,</span>
    outputTokens<span class="token punctuation">:</span> <span class="token number">500</span>
<span class="token punctuation">)</span><span class="token punctuation">;</span>
Console<span class="token punctuation">.</span><span class="token function">WriteLine</span><span class="token punctuation">(</span>$<span class="token string">"Cost: ${cost:F4}"</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Cost: $0.0475</span>
</code></pre>
<p><strong>Capability checking:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">var</span> model <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetModelByCode</span><span class="token punctuation">(</span><span class="token string">"gpt-3.5-turbo"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">if</span> <span class="token punctuation">(</span>model<span class="token punctuation">.</span>SupportsStreaming<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token comment">// Use streaming for better UX</span>
    <span class="token keyword">await</span> <span class="token function">StreamingGenerate</span><span class="token punctuation">(</span><span class="token punctuation">.</span><span class="token punctuation">.</span><span class="token punctuation">.</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token keyword">if</span> <span class="token punctuation">(</span>model<span class="token punctuation">.</span>SupportsFunctionCalling<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token comment">// Use function calling for structured output</span>
    <span class="token keyword">await</span> <span class="token function">FunctionCallingGenerate</span><span class="token punctuation">(</span><span class="token punctuation">.</span><span class="token punctuation">.</span><span class="token punctuation">.</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>model<span class="token punctuation">.</span><span class="token function">CanHandle</span><span class="token punctuation">(</span>tokenCount<span class="token punctuation">:</span> <span class="token number">10000</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">Exception</span><span class="token punctuation">(</span>$<span class="token string">"Token count exceeds model limit {model.MaxTokens}"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="aiapikey---rate-limiting--usage-tracking">4.3.3. AiApiKey - Rate Limiting &amp; Usage Tracking</h3>
<p><strong>Bài toán:</strong></p>
<pre><code>OpenAI API có giới hạn:
- 3,500 requests/day (free tier)
- 10,000 requests/month
- Nếu vượt → Bị block → App crash
</code></pre>
<p><strong>Solution:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">AiApiKey</span> <span class="token punctuation">:</span> BaseEntity
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span> DailyRateLimit <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token number">3500</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span> MonthlyRateLimit <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token number">10000</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span> DailyUsageCount <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span> MonthlyUsageCount <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>
    
    <span class="token keyword">public</span> <span class="token keyword">bool</span> <span class="token function">IsDailyLimitReached</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=</span><span class="token operator">&gt;</span> 
        DailyRateLimit<span class="token punctuation">.</span>HasValue <span class="token operator">&amp;&amp;</span> DailyUsageCount <span class="token operator">&gt;=</span> DailyRateLimit<span class="token punctuation">.</span>Value<span class="token punctuation">;</span>
    
    <span class="token keyword">public</span> <span class="token keyword">bool</span> <span class="token function">CanBeUsed</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=</span><span class="token operator">&gt;</span>
        IsActive <span class="token operator">&amp;&amp;</span> <span class="token operator">!</span><span class="token function">IsExpired</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">&amp;&amp;</span> <span class="token operator">!</span><span class="token function">IsDailyLimitReached</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">&amp;&amp;</span> <span class="token operator">!</span><span class="token function">IsMonthlyLimitReached</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Usage tracking:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Trước khi call API</span>
<span class="token keyword">var</span> apiKey <span class="token operator">=</span> provider<span class="token punctuation">.</span><span class="token function">GetRandomActiveApiKey</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>apiKey<span class="token punctuation">.</span><span class="token function">CanBeUsed</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token comment">// Try another key or fail</span>
<span class="token punctuation">}</span>

<span class="token comment">// Call API</span>
<span class="token keyword">var</span> response <span class="token operator">=</span> <span class="token keyword">await</span> <span class="token function">CallOpenAI</span><span class="token punctuation">(</span>apiKey<span class="token punctuation">.</span>EncryptedKey<span class="token punctuation">,</span> prompt<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Sau khi call</span>
apiKey<span class="token punctuation">.</span><span class="token function">RecordUsage</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// DailyUsageCount++, MonthlyUsageCount++</span>
<span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">SaveChanges</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p><strong>Auto-reset:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Background job chạy mỗi ngày 00:00</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">DailyApiKeyResetJob</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">async</span> Task <span class="token function">Execute</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">var</span> allKeys <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetAllApiKeys</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">foreach</span> <span class="token punctuation">(</span><span class="token keyword">var</span> key <span class="token keyword">in</span> allKeys<span class="token punctuation">)</span>
        <span class="token punctuation">{</span>
            key<span class="token punctuation">.</span><span class="token function">ResetDailyUsage</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token punctuation">}</span>
        <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">SaveChanges</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// Background job chạy mỗi tháng ngày 1</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">MonthlyApiKeyResetJob</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">async</span> Task <span class="token function">Execute</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">var</span> allKeys <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetAllApiKeys</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">foreach</span> <span class="token punctuation">(</span><span class="token keyword">var</span> key <span class="token keyword">in</span> allKeys<span class="token punctuation">)</span>
        <span class="token punctuation">{</span>
            key<span class="token punctuation">.</span><span class="token function">ResetMonthlyUsage</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token punctuation">}</span>
        <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">SaveChanges</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="aiprompt---prompt-template-management">4.3.4. AiPrompt - Prompt Template Management</h3>
<p><strong>Tại sao cần?</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ❌ BAD - Hardcode prompt trong code</span>
<span class="token keyword">var</span> prompt <span class="token operator">=</span> $<span class="token string">@"
Translate the following Japanese to Vietnamese:
Japanese: {sentence.RawText}
Vietnamese:
"</span><span class="token punctuation">;</span>

<span class="token comment">// Vấn đề:</span>
<span class="token comment">// - Muốn đổi prompt → Phải deploy lại code</span>
<span class="token comment">// - Không track version</span>
<span class="token comment">// - Không A/B test được</span>

<span class="token comment">// ✅ GOOD - Store trong database</span>
<span class="token keyword">var</span> prompt <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetPromptByTaskType</span><span class="token punctuation">(</span>AiTaskType<span class="token punctuation">.</span>Translation<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">var</span> formattedPrompt <span class="token operator">=</span> prompt<span class="token punctuation">.</span><span class="token function">FormatPrompt</span><span class="token punctuation">(</span><span class="token keyword">new</span> <span class="token class-name">Dictionary</span><span class="token operator">&lt;</span><span class="token keyword">string</span><span class="token punctuation">,</span> <span class="token keyword">string</span><span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token punctuation">[</span><span class="token string">"text"</span><span class="token punctuation">]</span> <span class="token operator">=</span> sentence<span class="token punctuation">.</span>RawText<span class="token punctuation">,</span>
    <span class="token punctuation">[</span><span class="token string">"context"</span><span class="token punctuation">]</span> <span class="token operator">=</span> sentence<span class="token punctuation">.</span>Context
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p><strong>Versioning:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">UpdatePromptTemplate</span><span class="token punctuation">(</span><span class="token keyword">string</span> promptTemplate<span class="token punctuation">,</span> <span class="token keyword">bool</span> incrementVersion <span class="token operator">=</span> <span class="token keyword">true</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    PromptTemplate <span class="token operator">=</span> promptTemplate<span class="token punctuation">;</span>
    
    <span class="token keyword">if</span> <span class="token punctuation">(</span>incrementVersion<span class="token punctuation">)</span>
        Version<span class="token operator">++</span><span class="token punctuation">;</span> <span class="token comment">// Track changes</span>
    
    UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// History</span>
<span class="token comment">// Version 1: "Translate {text} to Vietnamese"</span>
<span class="token comment">// Version 2: "Translate {text} to Vietnamese. Context: {context}"</span>
<span class="token comment">// Version 3: "Translate {text} to Vietnamese. Use polite form. Context: {context}"</span>
</code></pre>
<p><strong>Variable extraction &amp; validation:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> IEnumerable<span class="token operator">&lt;</span><span class="token keyword">string</span><span class="token operator">&gt;</span> <span class="token function">GetPlaceholders</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token comment">// "Translate {text} in context {context}" </span>
    <span class="token comment">// → ["text", "context"]</span>
    
    <span class="token keyword">var</span> placeholders <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">List</span><span class="token operator">&lt;</span><span class="token keyword">string</span><span class="token operator">&gt;</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">var</span> matches <span class="token operator">=</span> Regex<span class="token punctuation">.</span><span class="token function">Matches</span><span class="token punctuation">(</span>PromptTemplate<span class="token punctuation">,</span> <span class="token string">@"\{(\w+)\}"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">foreach</span> <span class="token punctuation">(</span>Match match <span class="token keyword">in</span> matches<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        placeholders<span class="token punctuation">.</span><span class="token function">Add</span><span class="token punctuation">(</span>match<span class="token punctuation">.</span>Groups<span class="token punctuation">[</span><span class="token number">1</span><span class="token punctuation">]</span><span class="token punctuation">.</span>Value<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
    
    <span class="token keyword">return</span> placeholders<span class="token punctuation">.</span><span class="token function">Distinct</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token keyword">public</span> <span class="token keyword">bool</span> <span class="token function">ValidateVariables</span><span class="token punctuation">(</span>Dictionary<span class="token operator">&lt;</span><span class="token keyword">string</span><span class="token punctuation">,</span> <span class="token keyword">string</span><span class="token operator">&gt;</span> variables<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">var</span> required <span class="token operator">=</span> <span class="token function">GetPlaceholders</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">return</span> required<span class="token punctuation">.</span><span class="token function">All</span><span class="token punctuation">(</span>p <span class="token operator">=</span><span class="token operator">&gt;</span> variables<span class="token punctuation">.</span><span class="token function">ContainsKey</span><span class="token punctuation">(</span>p<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// Sử dụng:</span>
<span class="token keyword">var</span> variables <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">Dictionary</span><span class="token operator">&lt;</span><span class="token keyword">string</span><span class="token punctuation">,</span> <span class="token keyword">string</span><span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token punctuation">[</span><span class="token string">"text"</span><span class="token punctuation">]</span> <span class="token operator">=</span> sentence<span class="token punctuation">.</span>RawText
    <span class="token comment">// Missing "context"!</span>
<span class="token punctuation">}</span><span class="token punctuation">;</span>

<span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>prompt<span class="token punctuation">.</span><span class="token function">ValidateVariables</span><span class="token punctuation">(</span>variables<span class="token punctuation">)</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Missing required variables"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="aitaskconfig---task-specific-configuration">4.3.5. AiTaskConfig - Task-specific Configuration</h3>
<p><strong>Bài toán:</strong></p>
<pre><code>Mỗi AI task có requirements khác nhau:
- Translation: Fast, nhiều requests/min
- Grammar notes: Slow, ít requests/min nhưng cần high quality model
- Vocabulary: Medium, batch processing
</code></pre>
<p><strong>Solution:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Translation task</span>
<span class="token keyword">var</span> translationConfig <span class="token operator">=</span> AiTaskConfig<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span>
    taskType<span class="token punctuation">:</span> AiTaskType<span class="token punctuation">.</span>Translation<span class="token punctuation">,</span>
    apiKeyId<span class="token punctuation">:</span> fastApiKey<span class="token punctuation">.</span>Id<span class="token punctuation">,</span>
    modelId<span class="token punctuation">:</span> gpt35Turbo<span class="token punctuation">.</span>Id<span class="token punctuation">,</span>
    promptId<span class="token punctuation">:</span> translationPrompt<span class="token punctuation">.</span>Id<span class="token punctuation">,</span>
    rpmLimit<span class="token punctuation">:</span> <span class="token number">60</span><span class="token punctuation">,</span>           <span class="token comment">// 60 requests/min</span>
    maxConcurrency<span class="token punctuation">:</span> <span class="token number">20</span><span class="token punctuation">,</span>     <span class="token comment">// 20 parallel requests</span>
    batchSize<span class="token punctuation">:</span> <span class="token number">50</span><span class="token punctuation">,</span>          <span class="token comment">// Process 50 sentences at once</span>
    maxRetries<span class="token punctuation">:</span> <span class="token number">3</span>
<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Grammar notes task</span>
<span class="token keyword">var</span> grammarConfig <span class="token operator">=</span> AiTaskConfig<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span>
    taskType<span class="token punctuation">:</span> AiTaskType<span class="token punctuation">.</span>GrammarNote<span class="token punctuation">,</span>
    apiKeyId<span class="token punctuation">:</span> premiumApiKey<span class="token punctuation">.</span>Id<span class="token punctuation">,</span>
    modelId<span class="token punctuation">:</span> gpt4<span class="token punctuation">.</span>Id<span class="token punctuation">,</span>       <span class="token comment">// Higher quality model</span>
    promptId<span class="token punctuation">:</span> grammarPrompt<span class="token punctuation">.</span>Id<span class="token punctuation">,</span>
    rpmLimit<span class="token punctuation">:</span> <span class="token number">10</span><span class="token punctuation">,</span>           <span class="token comment">// Slower</span>
    maxConcurrency<span class="token punctuation">:</span> <span class="token number">5</span><span class="token punctuation">,</span>
    batchSize<span class="token punctuation">:</span> <span class="token number">10</span><span class="token punctuation">,</span>
    maxRetries<span class="token punctuation">:</span> <span class="token number">5</span>           <span class="token comment">// More retries</span>
<span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p><strong>Rate limiting calculation:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">int</span> <span class="token function">CalculateDelayBetweenRequests</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token comment">// 60 requests/min → 1 request/second → 1000ms delay</span>
    <span class="token keyword">var</span> millisecondsPerMinute <span class="token operator">=</span> <span class="token number">60</span> <span class="token operator">*</span> <span class="token number">1000</span><span class="token punctuation">;</span>
    <span class="token keyword">return</span> millisecondsPerMinute <span class="token operator">/</span> RpmLimit<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// Sử dụng:</span>
<span class="token keyword">var</span> delay <span class="token operator">=</span> config<span class="token punctuation">.</span><span class="token function">CalculateDelayBetweenRequests</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// 1000ms</span>
<span class="token keyword">foreach</span> <span class="token punctuation">(</span><span class="token keyword">var</span> sentence <span class="token keyword">in</span> sentences<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">await</span> <span class="token function">ProcessSentence</span><span class="token punctuation">(</span>sentence<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">await</span> Task<span class="token punctuation">.</span><span class="token function">Delay</span><span class="token punctuation">(</span>delay<span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Rate limiting</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Exponential backoff retry:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> TimeSpan <span class="token function">GetRetryDelay</span><span class="token punctuation">(</span><span class="token keyword">int</span> attemptNumber<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>attemptNumber <span class="token operator">&lt;=</span> <span class="token number">0</span><span class="token punctuation">)</span>
        <span class="token keyword">return</span> TimeSpan<span class="token punctuation">.</span>Zero<span class="token punctuation">;</span>

    <span class="token comment">// Attempt 1: 5s</span>
    <span class="token comment">// Attempt 2: 10s</span>
    <span class="token comment">// Attempt 3: 20s</span>
    <span class="token comment">// Attempt 4: 40s</span>
    <span class="token comment">// Attempt 5: 80s (max 300s = 5 min)</span>
    <span class="token keyword">var</span> exponentialDelay <span class="token operator">=</span> Math<span class="token punctuation">.</span><span class="token function">Pow</span><span class="token punctuation">(</span><span class="token number">2</span><span class="token punctuation">,</span> attemptNumber <span class="token operator">-</span> <span class="token number">1</span><span class="token punctuation">)</span> <span class="token operator">*</span> RetryDelaySeconds<span class="token punctuation">;</span>
    <span class="token keyword">return</span> TimeSpan<span class="token punctuation">.</span><span class="token function">FromSeconds</span><span class="token punctuation">(</span>Math<span class="token punctuation">.</span><span class="token function">Min</span><span class="token punctuation">(</span>exponentialDelay<span class="token punctuation">,</span> <span class="token number">300</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// Sử dụng:</span>
<span class="token keyword">for</span> <span class="token punctuation">(</span><span class="token keyword">int</span> attempt <span class="token operator">=</span> <span class="token number">1</span><span class="token punctuation">;</span> attempt <span class="token operator">&lt;=</span> config<span class="token punctuation">.</span>MaxRetries<span class="token punctuation">;</span> attempt<span class="token operator">++</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">try</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">return</span> <span class="token keyword">await</span> <span class="token function">CallAPI</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
    <span class="token keyword">catch</span> <span class="token punctuation">(</span><span class="token class-name">Exception</span> ex<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>config<span class="token punctuation">.</span><span class="token function">ShouldRetry</span><span class="token punctuation">(</span>attempt<span class="token punctuation">)</span><span class="token punctuation">)</span>
            <span class="token keyword">throw</span><span class="token punctuation">;</span>
        
        <span class="token keyword">var</span> delay <span class="token operator">=</span> config<span class="token punctuation">.</span><span class="token function">GetRetryDelay</span><span class="token punctuation">(</span>attempt<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">await</span> Task<span class="token punctuation">.</span><span class="token function">Delay</span><span class="token punctuation">(</span>delay<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="aijobexecution---job-tracking">4.3.6. AiJobExecution - Job Tracking</h3>
<p><strong>Tại sao cần?</strong></p>
<pre><code>Processing 1 content = 150 sentences × 3 tasks = 450 AI jobs
Cần track:
- Cái nào đã xong?
- Cái nào failed? Error gì?
- Mất bao nhiêu tokens?
- Cost bao nhiêu?
- Mất bao lâu?
</code></pre>
<p><strong>Design:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">AiJobExecution</span> <span class="token punctuation">:</span> BaseEntity
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> Guid ContentId <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> Guid<span class="token operator">?</span> SentenceId <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> AiTaskType TaskType <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> AiJobStatus Status <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> <span class="token keyword">string</span><span class="token operator">?</span> InputData <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span><span class="token operator">?</span> OutputData <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span><span class="token operator">?</span> ErrorMessage <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> <span class="token keyword">int</span> AttemptCount <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span> InputTokens <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span> OutputTokens <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> <span class="token keyword">decimal</span><span class="token operator">?</span> EstimatedCost <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> DateTime<span class="token operator">?</span> StartedAt <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> DateTime<span class="token operator">?</span> CompletedAt <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span><span class="token operator">?</span> DurationMilliseconds <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>State machine:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Pending → InProgress → Completed/Failed</span>

<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">Start</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>Status <span class="token operator">!=</span> AiJobStatus<span class="token punctuation">.</span>Pending <span class="token operator">&amp;&amp;</span> Status <span class="token operator">!=</span> AiJobStatus<span class="token punctuation">.</span>Failed<span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"Can only start Pending or Failed jobs"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

    Status <span class="token operator">=</span> AiJobStatus<span class="token punctuation">.</span>InProgress<span class="token punctuation">;</span>
    StartedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    AttemptCount<span class="token operator">++</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">Complete</span><span class="token punctuation">(</span><span class="token keyword">string</span> outputData<span class="token punctuation">,</span> <span class="token keyword">int</span> inputTokens<span class="token punctuation">,</span> <span class="token keyword">int</span> outputTokens<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    Status <span class="token operator">=</span> AiJobStatus<span class="token punctuation">.</span>Completed<span class="token punctuation">;</span>
    OutputData <span class="token operator">=</span> outputData<span class="token punctuation">;</span>
    InputTokens <span class="token operator">=</span> inputTokens<span class="token punctuation">;</span>
    OutputTokens <span class="token operator">=</span> outputTokens<span class="token punctuation">;</span>
    CompletedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    
    <span class="token keyword">if</span> <span class="token punctuation">(</span>StartedAt<span class="token punctuation">.</span>HasValue<span class="token punctuation">)</span>
        DurationMilliseconds <span class="token operator">=</span> <span class="token punctuation">(</span><span class="token keyword">int</span><span class="token punctuation">)</span><span class="token punctuation">(</span>CompletedAt<span class="token punctuation">.</span>Value <span class="token operator">-</span> StartedAt<span class="token punctuation">.</span>Value<span class="token punctuation">)</span><span class="token punctuation">.</span>TotalMilliseconds<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">Fail</span><span class="token punctuation">(</span><span class="token keyword">string</span> errorMessage<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    Status <span class="token operator">=</span> AiJobStatus<span class="token punctuation">.</span>Failed<span class="token punctuation">;</span>
    ErrorMessage <span class="token operator">=</span> errorMessage<span class="token punctuation">;</span>
    FailedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Usage:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Create job</span>
<span class="token keyword">var</span> job <span class="token operator">=</span> AiJobExecution<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span>
    contentId<span class="token punctuation">:</span> content<span class="token punctuation">.</span>Id<span class="token punctuation">,</span>
    taskType<span class="token punctuation">:</span> AiTaskType<span class="token punctuation">.</span>Translation<span class="token punctuation">,</span>
    configId<span class="token punctuation">:</span> config<span class="token punctuation">.</span>Id<span class="token punctuation">,</span>
    sentenceId<span class="token punctuation">:</span> sentence<span class="token punctuation">.</span>Id<span class="token punctuation">,</span>
    inputData<span class="token punctuation">:</span> sentence<span class="token punctuation">.</span>RawText
<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">AddAsync</span><span class="token punctuation">(</span>job<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Start</span>
job<span class="token punctuation">.</span><span class="token function">Start</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">SaveChanges</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Process</span>
<span class="token keyword">try</span>
<span class="token punctuation">{</span>
    <span class="token keyword">var</span> response <span class="token operator">=</span> <span class="token keyword">await</span> <span class="token function">CallOpenAI</span><span class="token punctuation">(</span>job<span class="token punctuation">.</span>InputData<span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    job<span class="token punctuation">.</span><span class="token function">Complete</span><span class="token punctuation">(</span>
        outputData<span class="token punctuation">:</span> response<span class="token punctuation">.</span>Text<span class="token punctuation">,</span>
        inputTokens<span class="token punctuation">:</span> response<span class="token punctuation">.</span>Usage<span class="token punctuation">.</span>PromptTokens<span class="token punctuation">,</span>
        outputTokens<span class="token punctuation">:</span> response<span class="token punctuation">.</span>Usage<span class="token punctuation">.</span>CompletionTokens
    <span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token comment">// Calculate cost</span>
    <span class="token keyword">var</span> model <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetModelById</span><span class="token punctuation">(</span>config<span class="token punctuation">.</span>ModelId<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">var</span> cost <span class="token operator">=</span> model<span class="token punctuation">.</span><span class="token function">CalculateCost</span><span class="token punctuation">(</span>job<span class="token punctuation">.</span>InputTokens<span class="token punctuation">,</span> job<span class="token punctuation">.</span>OutputTokens<span class="token punctuation">)</span><span class="token punctuation">;</span>
    job<span class="token punctuation">.</span>EstimatedCost <span class="token operator">=</span> cost<span class="token punctuation">;</span>
<span class="token punctuation">}</span>
<span class="token keyword">catch</span> <span class="token punctuation">(</span><span class="token class-name">Exception</span> ex<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    job<span class="token punctuation">.</span><span class="token function">Fail</span><span class="token punctuation">(</span>ex<span class="token punctuation">.</span>Message<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">SaveChanges</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p><strong>Analytics:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Total cost for content</span>
<span class="token keyword">var</span> totalCost <span class="token operator">=</span> <span class="token keyword">await</span> _repository
    <span class="token punctuation">.</span><span class="token function">GetJobsByContentId</span><span class="token punctuation">(</span>contentId<span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">Where</span><span class="token punctuation">(</span>j <span class="token operator">=</span><span class="token operator">&gt;</span> j<span class="token punctuation">.</span>EstimatedCost<span class="token punctuation">.</span>HasValue<span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">SumAsync</span><span class="token punctuation">(</span>j <span class="token operator">=</span><span class="token operator">&gt;</span> j<span class="token punctuation">.</span>EstimatedCost<span class="token punctuation">.</span>Value<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Average duration</span>
<span class="token keyword">var</span> avgDuration <span class="token operator">=</span> <span class="token keyword">await</span> _repository
    <span class="token punctuation">.</span><span class="token function">GetJobsByTaskType</span><span class="token punctuation">(</span>AiTaskType<span class="token punctuation">.</span>Translation<span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">Where</span><span class="token punctuation">(</span>j <span class="token operator">=</span><span class="token operator">&gt;</span> j<span class="token punctuation">.</span>DurationMilliseconds<span class="token punctuation">.</span>HasValue<span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">AverageAsync</span><span class="token punctuation">(</span>j <span class="token operator">=</span><span class="token operator">&gt;</span> j<span class="token punctuation">.</span>DurationMilliseconds<span class="token punctuation">.</span>Value<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Failure rate</span>
<span class="token keyword">var</span> jobs <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetJobsByContentId</span><span class="token punctuation">(</span>contentId<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">var</span> failureRate <span class="token operator">=</span> <span class="token punctuation">(</span><span class="token keyword">double</span><span class="token punctuation">)</span>jobs<span class="token punctuation">.</span><span class="token function">Count</span><span class="token punctuation">(</span>j <span class="token operator">=</span><span class="token operator">&gt;</span> j<span class="token punctuation">.</span><span class="token function">IsFailed</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span> <span class="token operator">/</span> jobs<span class="token punctuation">.</span>Count <span class="token operator">*</span> <span class="token number">100</span><span class="token punctuation">;</span>
</code></pre>
<hr>
<h2 id="system--audit-domain">4.4. System &amp; Audit Domain</h2>
<h3 id="auditlog---compliance--security">4.4.1. AuditLog - Compliance &amp; Security</h3>
<p><strong>Tại sao cần?</strong></p>
<ol>
<li><strong>Compliance</strong>: GDPR, SOC 2 require audit trails</li>
<li><strong>Security</strong>: Track suspicious activities</li>
<li><strong>Debugging</strong>: “Ai xóa content này?”</li>
<li><strong>Analytics</strong>: User behavior patterns</li>
</ol>
<p><strong>What to log:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">enum</span> AuditAction
<span class="token punctuation">{</span>
    Create<span class="token punctuation">,</span>           <span class="token comment">// User tạo content mới</span>
    Update<span class="token punctuation">,</span>           <span class="token comment">// User sửa content</span>
    Delete<span class="token punctuation">,</span>           <span class="token comment">// User xóa (soft delete)</span>
    SoftDelete<span class="token punctuation">,</span>       <span class="token comment">// System soft delete</span>
    Restore<span class="token punctuation">,</span>          <span class="token comment">// Khôi phục</span>
    Publish<span class="token punctuation">,</span>          <span class="token comment">// Publish content</span>
    Unpublish<span class="token punctuation">,</span>        <span class="token comment">// Unpublish</span>
    Archive<span class="token punctuation">,</span>          <span class="token comment">// Archive</span>
    Login<span class="token punctuation">,</span>            <span class="token comment">// User login</span>
    Logout<span class="token punctuation">,</span>           <span class="token comment">// User logout</span>
    PasswordChange<span class="token punctuation">,</span>   <span class="token comment">// Đổi password</span>
    RoleChange<span class="token punctuation">,</span>       <span class="token comment">// Admin đổi role của user</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Usage:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Trong Application Layer / Service</span>
<span class="token keyword">public</span> <span class="token keyword">async</span> Task<span class="token operator">&lt;</span>Result<span class="token operator">&gt;</span> <span class="token function">PublishContentAsync</span><span class="token punctuation">(</span>Guid contentId<span class="token punctuation">,</span> Guid userId<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">var</span> content <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetByIdAsync</span><span class="token punctuation">(</span>contentId<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">var</span> user <span class="token operator">=</span> <span class="token keyword">await</span> _userRepository<span class="token punctuation">.</span><span class="token function">GetByIdAsync</span><span class="token punctuation">(</span>userId<span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">var</span> oldStatus <span class="token operator">=</span> content<span class="token punctuation">.</span>Status<span class="token punctuation">;</span> <span class="token comment">// Draft</span>
    content<span class="token punctuation">.</span><span class="token function">MarkAsPublished</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">var</span> newStatus <span class="token operator">=</span> content<span class="token punctuation">.</span>Status<span class="token punctuation">;</span> <span class="token comment">// Published</span>
    
    <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">SaveAsync</span><span class="token punctuation">(</span>content<span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token comment">// Log audit</span>
    <span class="token keyword">var</span> auditLog <span class="token operator">=</span> AuditLog<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span>
        entityType<span class="token punctuation">:</span> <span class="token function">nameof</span><span class="token punctuation">(</span>ContentInfo<span class="token punctuation">)</span><span class="token punctuation">,</span>
        entityId<span class="token punctuation">:</span> content<span class="token punctuation">.</span>Id<span class="token punctuation">,</span>
        action<span class="token punctuation">:</span> AuditAction<span class="token punctuation">.</span>Publish<span class="token punctuation">,</span>
        userId<span class="token punctuation">:</span> user<span class="token punctuation">.</span>Id<span class="token punctuation">,</span>
        userEmail<span class="token punctuation">:</span> user<span class="token punctuation">.</span>Email<span class="token punctuation">,</span>
        oldValues<span class="token punctuation">:</span> JsonSerializer<span class="token punctuation">.</span><span class="token function">Serialize</span><span class="token punctuation">(</span><span class="token keyword">new</span> <span class="token punctuation">{</span> Status <span class="token operator">=</span> oldStatus <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
        newValues<span class="token punctuation">:</span> JsonSerializer<span class="token punctuation">.</span><span class="token function">Serialize</span><span class="token punctuation">(</span><span class="token keyword">new</span> <span class="token punctuation">{</span> Status <span class="token operator">=</span> newStatus <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
        ipAddress<span class="token punctuation">:</span> _httpContext<span class="token punctuation">.</span>Connection<span class="token punctuation">.</span>RemoteIpAddress<span class="token operator">?</span><span class="token punctuation">.</span><span class="token function">ToString</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
        userAgent<span class="token punctuation">:</span> _httpContext<span class="token punctuation">.</span>Request<span class="token punctuation">.</span>Headers<span class="token punctuation">[</span><span class="token string">"User-Agent"</span><span class="token punctuation">]</span><span class="token punctuation">.</span><span class="token function">ToString</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">await</span> _auditRepository<span class="token punctuation">.</span><span class="token function">AddAsync</span><span class="token punctuation">(</span>auditLog<span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">return</span> Result<span class="token punctuation">.</span><span class="token function">Success</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Queries:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Xem ai đã edit content này</span>
<span class="token keyword">var</span> logs <span class="token operator">=</span> <span class="token keyword">await</span> _repository
    <span class="token punctuation">.</span><span class="token function">GetAllAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">Where</span><span class="token punctuation">(</span>l <span class="token operator">=</span><span class="token operator">&gt;</span> l<span class="token punctuation">.</span>EntityType <span class="token operator">==</span> <span class="token function">nameof</span><span class="token punctuation">(</span>ContentInfo<span class="token punctuation">)</span> 
             <span class="token operator">&amp;&amp;</span> l<span class="token punctuation">.</span>EntityId <span class="token operator">==</span> contentId
             <span class="token operator">&amp;&amp;</span> l<span class="token punctuation">.</span>Action <span class="token operator">==</span> AuditAction<span class="token punctuation">.</span>Update<span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">OrderByDescending</span><span class="token punctuation">(</span>l <span class="token operator">=</span><span class="token operator">&gt;</span> l<span class="token punctuation">.</span>CreatedAt<span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">ToListAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token keyword">foreach</span> <span class="token punctuation">(</span><span class="token keyword">var</span> log <span class="token keyword">in</span> logs<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    Console<span class="token punctuation">.</span><span class="token function">WriteLine</span><span class="token punctuation">(</span>$<span class="token string">"{log.CreatedAt}: {log.UserEmail} updated from {log.OldValues} to {log.NewValues}"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// Security: Suspicious login attempts</span>
<span class="token keyword">var</span> suspiciousLogins <span class="token operator">=</span> <span class="token keyword">await</span> _repository
    <span class="token punctuation">.</span><span class="token function">GetAllAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">Where</span><span class="token punctuation">(</span>l <span class="token operator">=</span><span class="token operator">&gt;</span> l<span class="token punctuation">.</span>Action <span class="token operator">==</span> AuditAction<span class="token punctuation">.</span>Login 
             <span class="token operator">&amp;&amp;</span> l<span class="token punctuation">.</span>CreatedAt <span class="token operator">&gt;=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">.</span><span class="token function">AddHours</span><span class="token punctuation">(</span><span class="token operator">-</span><span class="token number">1</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">GroupBy</span><span class="token punctuation">(</span>l <span class="token operator">=</span><span class="token operator">&gt;</span> l<span class="token punctuation">.</span>IpAddress<span class="token punctuation">)</span>
    <span class="token punctuation">.</span><span class="token function">Where</span><span class="token punctuation">(</span>g <span class="token operator">=</span><span class="token operator">&gt;</span> g<span class="token punctuation">.</span><span class="token function">Count</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">&gt;</span> <span class="token number">10</span><span class="token punctuation">)</span> <span class="token comment">// 10+ logins trong 1 giờ</span>
    <span class="token punctuation">.</span><span class="token function">ToListAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h3 id="systemconfiguration---centralized-settings">4.4.2. SystemConfiguration - Centralized Settings</h3>
<p><strong>Tại sao cần?</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ❌ BAD - Hardcode trong code</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">EmailService</span>
<span class="token punctuation">{</span>
    <span class="token keyword">private</span> <span class="token keyword">const</span> <span class="token keyword">string</span> SmtpHost <span class="token operator">=</span> <span class="token string">"smtp.gmail.com"</span><span class="token punctuation">;</span>
    <span class="token keyword">private</span> <span class="token keyword">const</span> <span class="token keyword">int</span> SmtpPort <span class="token operator">=</span> <span class="token number">587</span><span class="token punctuation">;</span>
    <span class="token comment">// Muốn đổi → Deploy lại code</span>
<span class="token punctuation">}</span>

<span class="token comment">// ✅ GOOD - Store trong database</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">EmailService</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">async</span> Task <span class="token function">SendEmail</span><span class="token punctuation">(</span><span class="token keyword">string</span> to<span class="token punctuation">,</span> <span class="token keyword">string</span> subject<span class="token punctuation">,</span> <span class="token keyword">string</span> body<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">var</span> smtpHost <span class="token operator">=</span> <span class="token keyword">await</span> _config<span class="token punctuation">.</span><span class="token function">GetValue</span><span class="token punctuation">(</span><span class="token string">"email:smtp:host"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">var</span> smtpPort <span class="token operator">=</span> <span class="token keyword">await</span> _config<span class="token punctuation">.</span><span class="token function">GetIntValue</span><span class="token punctuation">(</span><span class="token string">"email:smtp:port"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        <span class="token comment">// Use values</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Categories:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// General</span>
<span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">AddAsync</span><span class="token punctuation">(</span>SystemConfiguration<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span>
    key<span class="token punctuation">:</span> <span class="token string">"app:name"</span><span class="token punctuation">,</span>
    <span class="token keyword">value</span><span class="token punctuation">:</span> <span class="token string">"KotobaOS"</span><span class="token punctuation">,</span>
    category<span class="token punctuation">:</span> <span class="token string">"General"</span>
<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Email</span>
<span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">AddAsync</span><span class="token punctuation">(</span>SystemConfiguration<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span>
    key<span class="token punctuation">:</span> <span class="token string">"email:smtp:host"</span><span class="token punctuation">,</span>
    <span class="token keyword">value</span><span class="token punctuation">:</span> <span class="token string">"smtp.gmail.com"</span><span class="token punctuation">,</span>
    category<span class="token punctuation">:</span> <span class="token string">"Email"</span>
<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// AI</span>
<span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">AddAsync</span><span class="token punctuation">(</span>SystemConfiguration<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span>
    key<span class="token punctuation">:</span> <span class="token string">"ai:default_provider"</span><span class="token punctuation">,</span>
    <span class="token keyword">value</span><span class="token punctuation">:</span> <span class="token string">"openai"</span><span class="token punctuation">,</span>
    category<span class="token punctuation">:</span> <span class="token string">"AI"</span>
<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Feature Flags</span>
<span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">AddAsync</span><span class="token punctuation">(</span>SystemConfiguration<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span>
    key<span class="token punctuation">:</span> <span class="token string">"feature:ai_processing_enabled"</span><span class="token punctuation">,</span>
    <span class="token keyword">value</span><span class="token punctuation">:</span> <span class="token string">"true"</span><span class="token punctuation">,</span>
    category<span class="token punctuation">:</span> <span class="token string">"FeatureFlags"</span>
<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Secrets (encrypted)</span>
<span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">AddAsync</span><span class="token punctuation">(</span>SystemConfiguration<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span>
    key<span class="token punctuation">:</span> <span class="token string">"payment:stripe:secret_key"</span><span class="token punctuation">,</span>
    <span class="token keyword">value</span><span class="token punctuation">:</span> encryptedValue<span class="token punctuation">,</span>
    category<span class="token punctuation">:</span> <span class="token string">"Payment"</span><span class="token punctuation">,</span>
    isEncrypted<span class="token punctuation">:</span> <span class="token keyword">true</span>
<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<p><strong>Type-safe getters:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">bool</span> <span class="token function">GetBoolValue</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=</span><span class="token operator">&gt;</span> <span class="token keyword">bool</span><span class="token punctuation">.</span><span class="token function">TryParse</span><span class="token punctuation">(</span>Value<span class="token punctuation">,</span> <span class="token keyword">out</span> <span class="token keyword">var</span> result<span class="token punctuation">)</span> <span class="token operator">&amp;&amp;</span> result<span class="token punctuation">;</span>
<span class="token keyword">public</span> <span class="token keyword">int</span> <span class="token function">GetIntValue</span><span class="token punctuation">(</span><span class="token keyword">int</span> defaultValue <span class="token operator">=</span> <span class="token number">0</span><span class="token punctuation">)</span> <span class="token operator">=</span><span class="token operator">&gt;</span> <span class="token keyword">int</span><span class="token punctuation">.</span><span class="token function">TryParse</span><span class="token punctuation">(</span>Value<span class="token punctuation">,</span> <span class="token keyword">out</span> <span class="token keyword">var</span> result<span class="token punctuation">)</span> <span class="token operator">?</span> result <span class="token punctuation">:</span> defaultValue<span class="token punctuation">;</span>

<span class="token comment">// Usage</span>
<span class="token keyword">var</span> aiEnabled <span class="token operator">=</span> <span class="token keyword">await</span> _config<span class="token punctuation">.</span><span class="token function">GetConfigByKey</span><span class="token punctuation">(</span><span class="token string">"feature:ai_processing_enabled"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">if</span> <span class="token punctuation">(</span>aiEnabled<span class="token punctuation">.</span><span class="token function">GetBoolValue</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">await</span> <span class="token function">ProcessWithAI</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Read-only protection:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Critical configs</span>
<span class="token keyword">var</span> config <span class="token operator">=</span> SystemConfiguration<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span>
    key<span class="token punctuation">:</span> <span class="token string">"app:version"</span><span class="token punctuation">,</span>
    <span class="token keyword">value</span><span class="token punctuation">:</span> <span class="token string">"1.0.0"</span><span class="token punctuation">,</span>
    category<span class="token punctuation">:</span> <span class="token string">"General"</span><span class="token punctuation">,</span>
    isReadOnly<span class="token punctuation">:</span> <span class="token keyword">true</span>
<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">// Không ai đổi được</span>
config<span class="token punctuation">.</span><span class="token function">UpdateValue</span><span class="token punctuation">(</span><span class="token string">"2.0.0"</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// ← Throws exception!</span>
</code></pre>
<hr>
<h2 id="domain-events-1">5. Domain Events</h2>
<h3 id="tại-sao-cần-domain-events">5.1. Tại sao cần Domain Events?</h3>
<p><strong>Bài toán:</strong></p>
<pre><code>Khi user đăng ký:
1. Tạo user trong database ✅
2. Gửi email xác thực
3. Tạo welcome notification
4. Log vào analytics
5. Gửi webhook đến CRM
6. ...
</code></pre>
<p><strong>❌ BAD Solution:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">async</span> Task <span class="token function">RegisterUser</span><span class="token punctuation">(</span><span class="token keyword">string</span> email<span class="token punctuation">,</span> <span class="token keyword">string</span> password<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token comment">// 1. Create user</span>
    <span class="token keyword">var</span> user <span class="token operator">=</span> User<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span>email<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">await</span> _userRepository<span class="token punctuation">.</span><span class="token function">AddAsync</span><span class="token punctuation">(</span>user<span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token comment">// 2. Send email - ❌ Tight coupling!</span>
    <span class="token keyword">await</span> _emailService<span class="token punctuation">.</span><span class="token function">SendVerificationEmail</span><span class="token punctuation">(</span>user<span class="token punctuation">.</span>Email<span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token comment">// 3. Create notification - ❌ Tight coupling!</span>
    <span class="token keyword">await</span> _notificationService<span class="token punctuation">.</span><span class="token function">CreateWelcomeNotification</span><span class="token punctuation">(</span>user<span class="token punctuation">.</span>Id<span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token comment">// 4. Log analytics - ❌ Tight coupling!</span>
    <span class="token keyword">await</span> _analyticsService<span class="token punctuation">.</span><span class="token function">TrackUserRegistered</span><span class="token punctuation">(</span>user<span class="token punctuation">.</span>Id<span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token comment">// 5. Webhook - ❌ Tight coupling!</span>
    <span class="token keyword">await</span> _webhookService<span class="token punctuation">.</span><span class="token function">SendToCRM</span><span class="token punctuation">(</span>user<span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token comment">// Vấn đề:</span>
    <span class="token comment">// - Domain layer phụ thuộc vào Infrastructure (EmailService, etc.)</span>
    <span class="token comment">// - Thêm 1 action mới → Phải sửa domain code</span>
    <span class="token comment">// - Một service fail → Toàn bộ fail</span>
    <span class="token comment">// - Khó test</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>✅ GOOD Solution: Domain Events</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Domain Layer</span>
<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">VerifyEmail</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    EmailVerifiedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    Status <span class="token operator">=</span> UserStatus<span class="token punctuation">.</span>Active<span class="token punctuation">;</span>
    
    <span class="token comment">// Chỉ raise event!</span>
    <span class="token function">AddDomainEvent</span><span class="token punctuation">(</span><span class="token keyword">new</span> <span class="token class-name">UserEmailVerifiedEvent</span><span class="token punctuation">(</span>Id<span class="token punctuation">,</span> EmailVerifiedAt<span class="token punctuation">.</span>Value<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// Application Layer - Event Handlers</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">UserEmailVerifiedEventHandler</span> 
    <span class="token punctuation">:</span> INotificationHandler<span class="token operator">&lt;</span>UserEmailVerifiedEvent<span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">async</span> Task <span class="token function">Handle</span><span class="token punctuation">(</span>UserEmailVerifiedEvent evt<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">await</span> _emailService<span class="token punctuation">.</span><span class="token function">SendWelcomeEmail</span><span class="token punctuation">(</span>evt<span class="token punctuation">.</span>UserId<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">await</span> _notificationService<span class="token punctuation">.</span><span class="token function">CreateWelcomeNotification</span><span class="token punctuation">(</span>evt<span class="token punctuation">.</span>UserId<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">await</span> _analyticsService<span class="token punctuation">.</span><span class="token function">TrackEmailVerified</span><span class="token punctuation">(</span>evt<span class="token punctuation">.</span>UserId<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// Thêm handler mới? Không cần sửa Domain!</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">UserEmailVerifiedMarketingHandler</span> 
    <span class="token punctuation">:</span> INotificationHandler<span class="token operator">&lt;</span>UserEmailVerifiedEvent<span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">async</span> Task <span class="token function">Handle</span><span class="token punctuation">(</span>UserEmailVerifiedEvent evt<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">await</span> _crmService<span class="token punctuation">.</span><span class="token function">AddToMailingList</span><span class="token punctuation">(</span>evt<span class="token punctuation">.</span>UserId<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">await</span> _webhookService<span class="token punctuation">.</span><span class="token function">SendToZapier</span><span class="token punctuation">(</span>evt<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="design-pattern">5.2. Design Pattern</h3>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Base event</span>
<span class="token keyword">public</span> <span class="token keyword">abstract</span> <span class="token keyword">class</span> <span class="token class-name">DomainEvent</span> <span class="token punctuation">:</span> IDomainEvent
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> DateTime OccurredOn <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> Guid EventId <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>

    <span class="token keyword">protected</span> <span class="token function">DomainEvent</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        OccurredOn <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
        EventId <span class="token operator">=</span> Guid<span class="token punctuation">.</span><span class="token function">NewGuid</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// Specific event</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">ContentPublishedEvent</span> <span class="token punctuation">:</span> DomainEvent
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> Guid ContentId <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Title <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> DateTime PublishedAt <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token function">ContentPublishedEvent</span><span class="token punctuation">(</span>Guid contentId<span class="token punctuation">,</span> <span class="token keyword">string</span> title<span class="token punctuation">,</span> DateTime publishedAt<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        ContentId <span class="token operator">=</span> contentId<span class="token punctuation">;</span>
        Title <span class="token operator">=</span> title<span class="token punctuation">;</span>
        PublishedAt <span class="token operator">=</span> publishedAt<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="event-flow">5.3. Event Flow</h3>
<pre><code>┌─────────────────────────────────────────────────────────┐
│ 1. Domain Layer                                         │
│    content.MarkAsPublished()                            │
│    → AddDomainEvent(new ContentPublishedEvent(...))     │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│ 2. Infrastructure Layer (DbContext)                     │
│    await SaveChangesAsync()                             │
│    → Dispatch all domain events                         │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│ 3. Application Layer (Event Handlers)                   │
│    - NotificationHandler: Send notifications            │
│    - StatisticsHandler: Update statistics               │
│    - SearchHandler: Index to Elasticsearch              │
│    - CacheHandler: Invalidate cache                     │
└─────────────────────────────────────────────────────────┘
</code></pre>
<h3 id="tất-cả-events-trong-hệ-thống">5.4. Tất cả Events trong hệ thống</h3>
<h4 id="content-events"><strong>Content Events:</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp">ContentPublishedEvent          <span class="token comment">// Content được publish</span>
ContentArchivedEvent           <span class="token comment">// Content bị archive</span>
ContentProcessingStartedEvent  <span class="token comment">// Bắt đầu AI processing</span>
ContentProcessingCompletedEvent <span class="token comment">// AI processing xong</span>
ContentProcessingFailedEvent   <span class="token comment">// AI processing failed</span>
</code></pre>
<h4 id="user-events"><strong>User Events:</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp">UserRegisteredEvent           <span class="token comment">// User đăng ký</span>
UserEmailVerifiedEvent        <span class="token comment">// Email được verify</span>
UserRoleChangedEvent          <span class="token comment">// Role thay đổi</span>
UserSubscriptionCreatedEvent  <span class="token comment">// Mua subscription</span>
UserPasswordChangedEvent      <span class="token comment">// Đổi password</span>
</code></pre>
<h4 id="ai-events"><strong>AI Events:</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp">AiJobStartedEvent    <span class="token comment">// AI job bắt đầu</span>
AiJobCompletedEvent  <span class="token comment">// AI job hoàn thành (có token, cost)</span>
AiJobFailedEvent     <span class="token comment">// AI job failed (có error message)</span>
</code></pre>
<h3 id="khi-nào-nên-tạo-event">5.5. Khi nào nên tạo Event?</h3>
<p><strong>Checklist:</strong></p>
<ul>
<li>✅ Action có side effects cần xử lý không đồng bộ</li>
<li>✅ Cần notify nhiều systems/modules khác nhau</li>
<li>✅ Cần decouple domain logic khỏi infrastructure</li>
<li>✅ Có thể có nhiều handlers trong tương lai</li>
<li>❌ Simple CRUD operation không cần side effects</li>
</ul>
<p><strong>Ví dụ:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ✅ CẦN event</span>
content<span class="token punctuation">.</span><span class="token function">MarkAsPublished</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> 
<span class="token comment">// → Nhiều hậu quả: notifications, search indexing, cache invalidation</span>

<span class="token comment">// ❌ KHÔNG CẦN event</span>
content<span class="token punctuation">.</span><span class="token function">UpdateTitle</span><span class="token punctuation">(</span><span class="token string">"New Title"</span><span class="token punctuation">)</span><span class="token punctuation">;</span> 
<span class="token comment">// → Chỉ update title, không có side effects</span>
</code></pre>
<hr>
<h2 id="value-objects">6. Value Objects</h2>
<h3 id="value-object-là-gì">6.1. Value Object là gì?</h3>
<p><strong>Định nghĩa:</strong></p>
<ul>
<li>Không có Identity (không có Id)</li>
<li>Immutable (không thay đổi sau khi tạo)</li>
<li>Được định nghĩa bởi attributes của nó</li>
<li>Có thể thay thế bằng object khác có cùng giá trị</li>
</ul>
<p><strong>So sánh:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Entity: Có identity</span>
<span class="token keyword">var</span> user1 <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">User</span> <span class="token punctuation">{</span> Id <span class="token operator">=</span> Guid<span class="token punctuation">.</span><span class="token function">NewGuid</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">,</span> Email <span class="token operator">=</span> <span class="token string">"test@example.com"</span> <span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token keyword">var</span> user2 <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">User</span> <span class="token punctuation">{</span> Id <span class="token operator">=</span> Guid<span class="token punctuation">.</span><span class="token function">NewGuid</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">,</span> Email <span class="token operator">=</span> <span class="token string">"test@example.com"</span> <span class="token punctuation">}</span><span class="token punctuation">;</span>
user1 <span class="token operator">==</span> user2 <span class="token comment">// FALSE - Khác Id!</span>

<span class="token comment">// Value Object: Không có identity</span>
<span class="token keyword">var</span> email1 <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">Email</span><span class="token punctuation">(</span><span class="token string">"test@example.com"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token keyword">var</span> email2 <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">Email</span><span class="token punctuation">(</span><span class="token string">"test@example.com"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
email1 <span class="token operator">==</span> email2 <span class="token comment">// TRUE - Cùng value!</span>
</code></pre>
<h3 id="khi-nào-cần-value-object">6.2. Khi nào cần Value Object?</h3>
<h4 id="ví-dụ-1-email"><strong>Ví dụ 1: Email</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ❌ BAD - Primitive obsession</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">User</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Email <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Validation phải lặp lại khắp nơi</span>
    <span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">UpdateEmail</span><span class="token punctuation">(</span><span class="token keyword">string</span> email<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token keyword">string</span><span class="token punctuation">.</span><span class="token function">IsNullOrWhiteSpace</span><span class="token punctuation">(</span>email<span class="token punctuation">)</span><span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Email required"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>Regex<span class="token punctuation">.</span><span class="token function">IsMatch</span><span class="token punctuation">(</span>email<span class="token punctuation">,</span> <span class="token string">@"^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$"</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Invalid email"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        Email <span class="token operator">=</span> email<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// ✅ GOOD - Value Object</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">Email</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Value <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> <span class="token function">Email</span><span class="token punctuation">(</span><span class="token keyword">string</span> <span class="token keyword">value</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token keyword">string</span><span class="token punctuation">.</span><span class="token function">IsNullOrWhiteSpace</span><span class="token punctuation">(</span><span class="token keyword">value</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Email required"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>Regex<span class="token punctuation">.</span><span class="token function">IsMatch</span><span class="token punctuation">(</span><span class="token keyword">value</span><span class="token punctuation">,</span> <span class="token string">@"^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$"</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Invalid email"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        Value <span class="token operator">=</span> <span class="token keyword">value</span><span class="token punctuation">.</span><span class="token function">ToLowerInvariant</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">Trim</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> <span class="token keyword">static</span> <span class="token keyword">implicit</span> <span class="token keyword">operator</span> <span class="token keyword">string</span><span class="token punctuation">(</span>Email email<span class="token punctuation">)</span> <span class="token operator">=</span><span class="token operator">&gt;</span> email<span class="token punctuation">.</span>Value<span class="token punctuation">;</span>
    <span class="token keyword">public</span> <span class="token keyword">override</span> <span class="token keyword">string</span> <span class="token function">ToString</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=</span><span class="token operator">&gt;</span> Value<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">User</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> Email Email <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Validation chỉ ở 1 chỗ!</span>
    <span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">UpdateEmail</span><span class="token punctuation">(</span>Email email<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        Email <span class="token operator">=</span> email<span class="token punctuation">;</span> <span class="token comment">// Already validated!</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// Usage</span>
<span class="token keyword">var</span> user <span class="token operator">=</span> User<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span><span class="token keyword">new</span> <span class="token class-name">Email</span><span class="token punctuation">(</span><span class="token string">"Test@Example.com"</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token comment">// Email tự động: lowercase, trim, validate</span>
</code></pre>
<h4 id="ví-dụ-2-money"><strong>Ví dụ 2: Money</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ❌ BAD</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">UserSubscription</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">decimal</span> Amount <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Currency <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Dễ nhầm:</span>
    <span class="token keyword">var</span> total <span class="token operator">=</span> sub1<span class="token punctuation">.</span>Amount <span class="token operator">+</span> sub2<span class="token punctuation">.</span>Amount<span class="token punctuation">;</span> <span class="token comment">// Cộng VND + USD???</span>
<span class="token punctuation">}</span>

<span class="token comment">// ✅ GOOD - Money Value Object</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">Money</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">decimal</span> Amount <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Currency <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> <span class="token function">Money</span><span class="token punctuation">(</span><span class="token keyword">decimal</span> amount<span class="token punctuation">,</span> <span class="token keyword">string</span> currency<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span>amount <span class="token operator">&lt;</span> <span class="token number">0</span><span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Amount cannot be negative"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token keyword">string</span><span class="token punctuation">.</span><span class="token function">IsNullOrWhiteSpace</span><span class="token punctuation">(</span>currency<span class="token punctuation">)</span><span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Currency required"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        Amount <span class="token operator">=</span> amount<span class="token punctuation">;</span>
        Currency <span class="token operator">=</span> currency<span class="token punctuation">.</span><span class="token function">ToUpperInvariant</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> Money <span class="token function">Add</span><span class="token punctuation">(</span>Money other<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span>Currency <span class="token operator">!=</span> other<span class="token punctuation">.</span>Currency<span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"Cannot add different currencies"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        <span class="token keyword">return</span> <span class="token keyword">new</span> <span class="token class-name">Money</span><span class="token punctuation">(</span>Amount <span class="token operator">+</span> other<span class="token punctuation">.</span>Amount<span class="token punctuation">,</span> Currency<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> Money <span class="token function">Multiply</span><span class="token punctuation">(</span><span class="token keyword">decimal</span> factor<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">return</span> <span class="token keyword">new</span> <span class="token class-name">Money</span><span class="token punctuation">(</span>Amount <span class="token operator">*</span> factor<span class="token punctuation">,</span> Currency<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">UserSubscription</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> Money Price <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Type-safe!</span>
    <span class="token keyword">var</span> total <span class="token operator">=</span> subscription1<span class="token punctuation">.</span>Price<span class="token punctuation">.</span><span class="token function">Add</span><span class="token punctuation">(</span>subscription2<span class="token punctuation">.</span>Price<span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<h4 id="ví-dụ-3-daterange"><strong>Ví dụ 3: DateRange</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">DateRange</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> DateTime Start <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> DateTime End <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> <span class="token function">DateRange</span><span class="token punctuation">(</span>DateTime start<span class="token punctuation">,</span> DateTime end<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span>end <span class="token operator">&lt;</span> start<span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"End must be after start"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        Start <span class="token operator">=</span> start<span class="token punctuation">;</span>
        End <span class="token operator">=</span> end<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> <span class="token keyword">bool</span> <span class="token function">Contains</span><span class="token punctuation">(</span>DateTime date<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">return</span> date <span class="token operator">&gt;=</span> Start <span class="token operator">&amp;&amp;</span> date <span class="token operator">&lt;=</span> End<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> <span class="token keyword">bool</span> <span class="token function">Overlaps</span><span class="token punctuation">(</span>DateRange other<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">return</span> Start <span class="token operator">&lt;</span> other<span class="token punctuation">.</span>End <span class="token operator">&amp;&amp;</span> End <span class="token operator">&gt;</span> other<span class="token punctuation">.</span>Start<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> <span class="token keyword">int</span> <span class="token function">GetDays</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">return</span> <span class="token punctuation">(</span>End <span class="token operator">-</span> Start<span class="token punctuation">)</span><span class="token punctuation">.</span>Days<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// Usage</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">UserSubscription</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> DateRange ValidityPeriod <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> <span class="token keyword">bool</span> <span class="token function">IsActive</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">return</span> ValidityPeriod<span class="token punctuation">.</span><span class="token function">Contains</span><span class="token punctuation">(</span>DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="khi-nào-không-cần-value-object">6.3. Khi nào KHÔNG cần Value Object?</h3>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// ❌ Over-engineering</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">UserName</span> <span class="token comment">// Không cần!</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Value <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token function">UserName</span><span class="token punctuation">(</span><span class="token keyword">string</span> <span class="token keyword">value</span><span class="token punctuation">)</span> <span class="token punctuation">{</span> Value <span class="token operator">=</span> <span class="token keyword">value</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">User</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> UserName DisplayName <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token comment">// Quá phức tạp cho string đơn giản</span>
<span class="token punctuation">}</span>

<span class="token comment">// ✅ Đủ rồi</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">User</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> DisplayName <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token comment">// String đơn giản, không cần Value Object</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Rule of thumb:</strong></p>
<ul>
<li>
<p>✅ CẦN Value Object nếu:</p>
<ul>
<li>Có validation phức tạp</li>
<li>Có business logic riêng</li>
<li>Có nhiều operations (Add, Multiply, Compare,…)</li>
<li>Dễ nhầm lẫn (Money, Email, URL,…)</li>
</ul>
</li>
<li>
<p>❌ KHÔNG CẦN nếu:</p>
<ul>
<li>Chỉ là string/int đơn giản</li>
<li>Không có validation</li>
<li>Không có business logic</li>
</ul>
</li>
</ul>
<h3 id="value-objects-trong-kotobaos-future">6.4. Value Objects trong KotobaOS (Future)</h3>
<p><strong>Đề xuất:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Email</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">Email</span> <span class="token punctuation">{</span> <span class="token punctuation">.</span><span class="token punctuation">.</span><span class="token punctuation">.</span> <span class="token punctuation">}</span>

<span class="token comment">// Money</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">Money</span> <span class="token punctuation">{</span> <span class="token punctuation">.</span><span class="token punctuation">.</span><span class="token punctuation">.</span> <span class="token punctuation">}</span>

<span class="token comment">// JlptLevel (có thể là Value Object thay vì Enum)</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">JlptLevel</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span> Value <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token comment">// 1-5</span>
    
    <span class="token keyword">public</span> <span class="token function">JlptLevel</span><span class="token punctuation">(</span><span class="token keyword">int</span> <span class="token keyword">value</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token keyword">value</span> <span class="token operator">&lt;</span> <span class="token number">1</span> <span class="token operator">||</span> <span class="token keyword">value</span> <span class="token operator">&gt;</span> <span class="token number">5</span><span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"JLPT level must be 1-5"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        Value <span class="token operator">=</span> <span class="token keyword">value</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> <span class="token keyword">bool</span> <span class="token function">IsHigher</span><span class="token punctuation">(</span>JlptLevel other<span class="token punctuation">)</span> <span class="token operator">=</span><span class="token operator">&gt;</span> Value <span class="token operator">&lt;</span> other<span class="token punctuation">.</span>Value<span class="token punctuation">;</span>
    <span class="token keyword">public</span> <span class="token keyword">bool</span> <span class="token function">IsLower</span><span class="token punctuation">(</span>JlptLevel other<span class="token punctuation">)</span> <span class="token operator">=</span><span class="token operator">&gt;</span> Value <span class="token operator">&gt;</span> other<span class="token punctuation">.</span>Value<span class="token punctuation">;</span>
    
    <span class="token keyword">public</span> <span class="token keyword">static</span> JlptLevel N5 <span class="token operator">=</span><span class="token operator">&gt;</span> <span class="token keyword">new</span><span class="token punctuation">(</span><span class="token number">5</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> <span class="token keyword">static</span> JlptLevel N4 <span class="token operator">=</span><span class="token operator">&gt;</span> <span class="token keyword">new</span><span class="token punctuation">(</span><span class="token number">4</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> <span class="token keyword">static</span> JlptLevel N3 <span class="token operator">=</span><span class="token operator">&gt;</span> <span class="token keyword">new</span><span class="token punctuation">(</span><span class="token number">3</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> <span class="token keyword">static</span> JlptLevel N2 <span class="token operator">=</span><span class="token operator">&gt;</span> <span class="token keyword">new</span><span class="token punctuation">(</span><span class="token number">2</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> <span class="token keyword">static</span> JlptLevel N1 <span class="token operator">=</span><span class="token operator">&gt;</span> <span class="token keyword">new</span><span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<h2 id="tư-duy-thiết-kế-entity-mới">7. Tư duy thiết kế Entity mới</h2>
<h3 id="process-thiết-kế-step-by-step">7.1. Process thiết kế (Step-by-step)</h3>
<h4 id="bước-1-xác-định-use-cases"><strong>Bước 1: Xác định use cases</strong></h4>
<p><strong>Ví dụ: Muốn thêm “Quiz” feature</strong></p>
<pre><code>Use cases:
1. Admin tạo quiz cho content
2. User làm quiz
3. Lưu kết quả quiz
4. Xem lịch sử quiz
5. Analytics: % đúng, thời gian làm,...
</code></pre>
<h4 id="bước-2-xác-định-entities-vs-value-objects"><strong>Bước 2: Xác định Entities vs Value Objects</strong></h4>
<pre><code>Entities (có Id, có lifecycle):
- Quiz (Id, Title, Questions, CreatedBy, ...)
- QuizQuestion (Id, Question, Answers, CorrectAnswer, ...)
- QuizAttempt (Id, UserId, QuizId, StartTime, EndTime, Score, ...)

Value Objects (không có Id, immutable):
- QuizAnswer (Text, IsCorrect)
- QuizScore (CorrectCount, TotalCount, Percentage)
</code></pre>
<h4 id="bước-3-xác-định-aggregate-root"><strong>Bước 3: Xác định Aggregate Root</strong></h4>
<pre><code>Quiz (Aggregate Root)
├── QuizQuestion (access qua Quiz)
└── QuizAnswer (access qua QuizQuestion)

QuizAttempt (Aggregate Root khác)
└── QuizAttemptAnswer (access qua QuizAttempt)
</code></pre>
<p><strong>Tại sao tách 2 Aggregates?</strong></p>
<ul>
<li>Quiz: Admin quản lý (create, edit)</li>
<li>QuizAttempt: User quản lý (take quiz, view results)</li>
<li>Khác lifecycle, khác responsibility</li>
</ul>
<h4 id="bước-4-xác-định-properties"><strong>Bước 4: Xác định Properties</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">Quiz</span> <span class="token punctuation">:</span> BaseEntity
<span class="token punctuation">{</span>
    <span class="token comment">// Identity</span>
    <span class="token keyword">public</span> Guid Id <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Basic info</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Title <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span><span class="token operator">?</span> Description <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> ContentTier Tier <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> ContentTier<span class="token punctuation">.</span>Free<span class="token punctuation">;</span>
    
    <span class="token comment">// Relations</span>
    <span class="token keyword">public</span> Guid<span class="token operator">?</span> ContentId <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token comment">// Optional: Gắn với content</span>
    <span class="token keyword">public</span> ContentInfo<span class="token operator">?</span> Content <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Business data</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span> TimeLimit <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token comment">// Seconds</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span> PassingScore <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token comment">// Percentage</span>
    <span class="token keyword">public</span> <span class="token keyword">bool</span> IsPublished <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token keyword">false</span><span class="token punctuation">;</span>
    
    <span class="token comment">// Collections</span>
    <span class="token keyword">public</span> List<span class="token operator">&lt;</span>QuizQuestion<span class="token operator">&gt;</span> Questions <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span> <span class="token operator">=</span> <span class="token punctuation">[</span><span class="token punctuation">]</span><span class="token punctuation">;</span>
    
    <span class="token comment">// Audit</span>
    <span class="token keyword">public</span> Guid CreatedBy <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> DateTime<span class="token operator">?</span> PublishedAt <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Checklist cho Properties:</strong></p>
<ul>
<li>✅ Private setters cho business-critical fields</li>
<li>✅ Default values hợp lý</li>
<li>✅ Navigation properties cho relationships</li>
<li>✅ Audit fields (CreatedBy, PublishedAt,…)</li>
</ul>
<h4 id="bước-5-factory-method"><strong>Bước 5: Factory Method</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">static</span> Quiz <span class="token function">Create</span><span class="token punctuation">(</span>
    <span class="token keyword">string</span> title<span class="token punctuation">,</span>
    Guid createdBy<span class="token punctuation">,</span>
    <span class="token keyword">string</span><span class="token operator">?</span> description <span class="token operator">=</span> <span class="token keyword">null</span><span class="token punctuation">,</span>
    <span class="token keyword">int</span> timeLimit <span class="token operator">=</span> <span class="token number">600</span><span class="token punctuation">,</span> <span class="token comment">// 10 minutes default</span>
    <span class="token keyword">int</span> passingScore <span class="token operator">=</span> <span class="token number">70</span><span class="token punctuation">,</span>
    ContentTier tier <span class="token operator">=</span> ContentTier<span class="token punctuation">.</span>Free<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token comment">// Validation</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token keyword">string</span><span class="token punctuation">.</span><span class="token function">IsNullOrWhiteSpace</span><span class="token punctuation">(</span>title<span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Title is required."</span><span class="token punctuation">,</span> <span class="token function">nameof</span><span class="token punctuation">(</span>title<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">if</span> <span class="token punctuation">(</span>title<span class="token punctuation">.</span>Length <span class="token operator">&gt;</span> <span class="token number">200</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Title cannot exceed 200 characters."</span><span class="token punctuation">,</span> <span class="token function">nameof</span><span class="token punctuation">(</span>title<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">if</span> <span class="token punctuation">(</span>createdBy <span class="token operator">==</span> Guid<span class="token punctuation">.</span>Empty<span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Creator ID is required."</span><span class="token punctuation">,</span> <span class="token function">nameof</span><span class="token punctuation">(</span>createdBy<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">if</span> <span class="token punctuation">(</span>timeLimit <span class="token operator">&lt;=</span> <span class="token number">0</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Time limit must be positive."</span><span class="token punctuation">,</span> <span class="token function">nameof</span><span class="token punctuation">(</span>timeLimit<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">if</span> <span class="token punctuation">(</span>passingScore <span class="token operator">&lt;</span> <span class="token number">0</span> <span class="token operator">||</span> passingScore <span class="token operator">&gt;</span> <span class="token number">100</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Passing score must be 0-100."</span><span class="token punctuation">,</span> <span class="token function">nameof</span><span class="token punctuation">(</span>passingScore<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">return</span> <span class="token keyword">new</span> <span class="token class-name">Quiz</span>
    <span class="token punctuation">{</span>
        Title <span class="token operator">=</span> title<span class="token punctuation">.</span><span class="token function">Trim</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
        Description <span class="token operator">=</span> description<span class="token operator">?</span><span class="token punctuation">.</span><span class="token function">Trim</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
        CreatedBy <span class="token operator">=</span> createdBy<span class="token punctuation">,</span>
        TimeLimit <span class="token operator">=</span> timeLimit<span class="token punctuation">,</span>
        PassingScore <span class="token operator">=</span> passingScore<span class="token punctuation">,</span>
        Tier <span class="token operator">=</span> tier
    <span class="token punctuation">}</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<h4 id="bước-6-business-logic-methods"><strong>Bước 6: Business Logic Methods</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Update methods</span>
<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">UpdateBasicInfo</span><span class="token punctuation">(</span><span class="token keyword">string</span> title<span class="token punctuation">,</span> <span class="token keyword">string</span><span class="token operator">?</span> description<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>IsPublished<span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"Cannot edit published quiz."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token keyword">string</span><span class="token punctuation">.</span><span class="token function">IsNullOrWhiteSpace</span><span class="token punctuation">(</span>title<span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ArgumentException</span><span class="token punctuation">(</span><span class="token string">"Title is required."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    Title <span class="token operator">=</span> title<span class="token punctuation">.</span><span class="token function">Trim</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    Description <span class="token operator">=</span> description<span class="token operator">?</span><span class="token punctuation">.</span><span class="token function">Trim</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// Collection management</span>
<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">AddQuestion</span><span class="token punctuation">(</span>QuizQuestion question<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>IsPublished<span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"Cannot add question to published quiz."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token keyword">if</span> <span class="token punctuation">(</span>question<span class="token punctuation">.</span>QuizId <span class="token operator">!=</span> Id<span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"Question must belong to this quiz."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    Questions<span class="token punctuation">.</span><span class="token function">Add</span><span class="token punctuation">(</span>question<span class="token punctuation">)</span><span class="token punctuation">;</span>
    UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// State transitions</span>
<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">Publish</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span>IsPublished<span class="token punctuation">)</span>
        <span class="token keyword">return</span><span class="token punctuation">;</span> <span class="token comment">// Idempotent</span>
    
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>Questions<span class="token punctuation">.</span><span class="token function">Any</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"Cannot publish quiz without questions."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    IsPublished <span class="token operator">=</span> <span class="token keyword">true</span><span class="token punctuation">;</span>
    PublishedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
    
    <span class="token function">AddDomainEvent</span><span class="token punctuation">(</span><span class="token keyword">new</span> <span class="token class-name">QuizPublishedEvent</span><span class="token punctuation">(</span>Id<span class="token punctuation">,</span> Title<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">Unpublish</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>IsPublished<span class="token punctuation">)</span>
        <span class="token keyword">return</span><span class="token punctuation">;</span>
    
    IsPublished <span class="token operator">=</span> <span class="token keyword">false</span><span class="token punctuation">;</span>
    PublishedAt <span class="token operator">=</span> <span class="token keyword">null</span><span class="token punctuation">;</span>
    UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// Query methods</span>
<span class="token keyword">public</span> <span class="token keyword">bool</span> <span class="token function">CanBeEdited</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=</span><span class="token operator">&gt;</span> <span class="token operator">!</span>IsPublished<span class="token punctuation">;</span>
<span class="token keyword">public</span> <span class="token keyword">int</span> <span class="token function">GetQuestionCount</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=</span><span class="token operator">&gt;</span> Questions<span class="token punctuation">.</span>Count<span class="token punctuation">;</span>
<span class="token keyword">public</span> <span class="token keyword">bool</span> <span class="token function">HasQuestions</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=</span><span class="token operator">&gt;</span> Questions<span class="token punctuation">.</span><span class="token function">Any</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h4 id="bước-7-validation--invariants"><strong>Bước 7: Validation &amp; Invariants</strong></h4>
<p><strong>Invariants = Rules luôn đúng:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Quiz MUST have:</span>
<span class="token comment">// 1. Title (not empty)</span>
<span class="token comment">// 2. Creator</span>
<span class="token comment">// 3. Valid time limit</span>
<span class="token comment">// 4. Valid passing score</span>

<span class="token comment">// Quiz published MUST have:</span>
<span class="token comment">// 5. At least 1 question</span>

<span class="token comment">// Enforce trong methods:</span>
<span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">Publish</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    <span class="token comment">// Invariant 5</span>
    <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>Questions<span class="token punctuation">.</span><span class="token function">Any</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"Cannot publish without questions."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    <span class="token comment">// ...</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="anti-patterns-cần-tránh">7.2. Anti-patterns cần tránh</h3>
<h4 id="❌-anemic-domain-model"><strong>❌ Anemic Domain Model</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// BAD - Chỉ có data, không có behavior</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">Quiz</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Title <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">bool</span> IsPublished <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> List<span class="token operator">&lt;</span>QuizQuestion<span class="token operator">&gt;</span> Questions <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// Logic nằm ở Service</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">QuizService</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">PublishQuiz</span><span class="token punctuation">(</span>Quiz quiz<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>quiz<span class="token punctuation">.</span>Questions<span class="token punctuation">.</span><span class="token function">Any</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">Exception</span><span class="token punctuation">(</span><span class="token string">"No questions"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        quiz<span class="token punctuation">.</span>IsPublished <span class="token operator">=</span> <span class="token keyword">true</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// → Domain model không có business logic = Anemic!</span>
</code></pre>
<h4 id="✅-rich-domain-model"><strong>✅ Rich Domain Model</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// GOOD - Có behavior</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">Quiz</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Title <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">bool</span> IsPublished <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> List<span class="token operator">&lt;</span>QuizQuestion<span class="token operator">&gt;</span> Questions <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">private</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">Publish</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token comment">// ← Business logic ở đây!</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>Questions<span class="token punctuation">.</span><span class="token function">Any</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">InvalidOperationException</span><span class="token punctuation">(</span><span class="token string">"Cannot publish without questions"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        IsPublished <span class="token operator">=</span> <span class="token keyword">true</span><span class="token punctuation">;</span>
        <span class="token function">AddDomainEvent</span><span class="token punctuation">(</span><span class="token keyword">new</span> <span class="token class-name">QuizPublishedEvent</span><span class="token punctuation">(</span>Id<span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// Service chỉ orchestrate</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">QuizService</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">async</span> Task <span class="token function">PublishQuiz</span><span class="token punctuation">(</span>Guid quizId<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">var</span> quiz <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetByIdAsync</span><span class="token punctuation">(</span>quizId<span class="token punctuation">)</span><span class="token punctuation">;</span>
        quiz<span class="token punctuation">.</span><span class="token function">Publish</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// ← Logic ở domain!</span>
        <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">SaveChangesAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h4 id="❌-god-object"><strong>❌ God Object</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// BAD - 1 class làm quá nhiều thứ</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">User</span> <span class="token punctuation">:</span> BaseEntity
<span class="token punctuation">{</span>
    <span class="token comment">// User info</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Email <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Profile</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> FirstName <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> LastName <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Auth</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> PasswordHash <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Progress</span>
    <span class="token keyword">public</span> List<span class="token operator">&lt;</span>ContentProgress<span class="token operator">&gt;</span> Progresses <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Quiz</span>
    <span class="token keyword">public</span> List<span class="token operator">&lt;</span>QuizAttempt<span class="token operator">&gt;</span> QuizAttempts <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Subscription</span>
    <span class="token keyword">public</span> SubscriptionType Subscription <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Settings</span>
    <span class="token keyword">public</span> <span class="token keyword">bool</span> EmailNotifications <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Theme <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// ... 50 more properties</span>
<span class="token punctuation">}</span>

<span class="token comment">// → Quá phức tạp, khó maintain!</span>
</code></pre>
<h4 id="✅-proper-separation"><strong>✅ Proper Separation</strong></h4>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// GOOD - Tách thành nhiều entities</span>
<span class="token function">User</span> <span class="token punctuation">(</span>Core<span class="token punctuation">)</span>
├── <span class="token function">UserProfile</span> <span class="token punctuation">(</span>Extended info<span class="token punctuation">)</span>
├── <span class="token function">UserAuth</span> <span class="token punctuation">(</span>Authentication<span class="token punctuation">)</span>
├── <span class="token function">UserSettings</span> <span class="token punctuation">(</span>Preferences<span class="token punctuation">)</span>
├── <span class="token function">UserSubscription</span> <span class="token punctuation">(</span>Payment<span class="token punctuation">)</span>
└── <span class="token function">UserContentProgress</span> <span class="token punctuation">(</span>Learning progress<span class="token punctuation">)</span>

<span class="token comment">// Mỗi entity có responsibility riêng</span>
<span class="token comment">// Load only what you need</span>
</code></pre>
<h3 id="checklist-khi-tạo-entity-mới">7.3. Checklist khi tạo Entity mới</h3>
<pre class=" language-markdown"><code class="prism  language-markdown">□ Use cases rõ ràng?
□ Đã xác định Aggregate Root?
□ Properties có private setters?
□ Có Factory Method với validation?
□ Business logic nằm trong entity?
□ State transitions được kiểm soát?
□ Có Domain Events cho side effects?
□ Có methods để query state?
□ Không vi phạm invariants?
□ Không phải God Object?
□ Test cases cho business logic?
</code></pre>
<hr>
<h2 id="bước-tiếp-theo---application-layer">8. Bước tiếp theo - Application Layer</h2>
<h3 id="application-layer-là-gì">8.1. Application Layer là gì?</h3>
<p><strong>Vai trò:</strong></p>
<ul>
<li>Orchestrate domain objects</li>
<li>Implement use cases</li>
<li>Handle transactions</li>
<li>Dispatch domain events</li>
<li>Coordinate infrastructure services</li>
</ul>
<p><strong>KHÔNG làm gì:</strong></p>
<ul>
<li>❌ Business logic (nằm ở Domain)</li>
<li>❌ Database queries (nằm ở Infrastructure)</li>
<li>❌ HTTP concerns (nằm ở API/Presentation)</li>
</ul>
<h3 id="cấu-trúc-application-layer">8.2. Cấu trúc Application Layer</h3>
<pre><code>KotobaOS.Application/
├── Common/
│   ├── Interfaces/
│   │   ├── IRepository.cs
│   │   ├── IUnitOfWork.cs
│   │   ├── ICurrentUserService.cs
│   │   └── IEmailService.cs
│   ├── Behaviors/
│   │   ├── ValidationBehavior.cs
│   │   └── LoggingBehavior.cs
│   └── Exceptions/
│       ├── NotFoundException.cs
│       └── ValidationException.cs
│
├── Users/
│   ├── Commands/
│   │   ├── RegisterUser/
│   │   │   ├── RegisterUserCommand.cs
│   │   │   ├── RegisterUserCommandHandler.cs
│   │   │   └── RegisterUserCommandValidator.cs
│   │   ├── VerifyEmail/
│   │   └── UpdateProfile/
│   ├── Queries/
│   │   ├── GetUser/
│   │   ├── GetUserProfile/
│   │   └── ListUsers/
│   └── Events/
│       ├── UserEmailVerifiedEventHandler.cs
│       └── UserRegisteredEventHandler.cs
│
├── Contents/
│   ├── Commands/
│   │   ├── CreateContent/
│   │   ├── PublishContent/
│   │   └── ArchiveContent/
│   ├── Queries/
│   │   ├── GetContent/
│   │   ├── ListContents/
│   │   └── GetContentProgress/
│   └── Events/
│       ├── ContentPublishedEventHandler.cs
│       └── ContentProcessingCompletedEventHandler.cs
│
└── AI/
    ├── Commands/
    │   ├── ProcessContent/
    │   └── RetryFailedJobs/
    ├── Queries/
    │   └── GetProcessingStatus/
    └── Services/
        ├── IAiService.cs
        └── AiService.cs
</code></pre>
<h3 id="cqrs-pattern">8.3. CQRS Pattern</h3>
<p><strong>Command vs Query:</strong></p>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Command: Thay đổi state</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">PublishContentCommand</span> <span class="token punctuation">:</span> IRequest<span class="token operator">&lt;</span>Result<span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> Guid ContentId <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// Query: Chỉ đọc data</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">GetContentQuery</span> <span class="token punctuation">:</span> IRequest<span class="token operator">&lt;</span>ContentDto<span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> Guid ContentId <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<p><strong>Tại sao tách riêng?</strong></p>
<ul>
<li>Command: Cần validation phức tạp, business rules</li>
<li>Query: Đơn giản, optimize cho performance</li>
<li>Dễ cache queries</li>
<li>Dễ scale (read replicas cho queries)</li>
</ul>
<h3 id="command-handler-example">8.4. Command Handler Example</h3>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Command</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">PublishContentCommand</span> <span class="token punctuation">:</span> IRequest<span class="token operator">&lt;</span>Result<span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> Guid ContentId <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// Validator</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">PublishContentCommandValidator</span> <span class="token punctuation">:</span> AbstractValidator<span class="token operator">&lt;</span>PublishContentCommand<span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token function">PublishContentCommandValidator</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token function">RuleFor</span><span class="token punctuation">(</span>x <span class="token operator">=</span><span class="token operator">&gt;</span> x<span class="token punctuation">.</span>ContentId<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">NotEmpty</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">WithMessage</span><span class="token punctuation">(</span><span class="token string">"Content ID is required."</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// Handler</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">PublishContentCommandHandler</span> 
    <span class="token punctuation">:</span> IRequestHandler<span class="token operator">&lt;</span>PublishContentCommand<span class="token punctuation">,</span> Result<span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token keyword">private</span> <span class="token keyword">readonly</span> IContentRepository _repository<span class="token punctuation">;</span>
    <span class="token keyword">private</span> <span class="token keyword">readonly</span> ICurrentUserService _currentUser<span class="token punctuation">;</span>
    <span class="token keyword">private</span> <span class="token keyword">readonly</span> IUnitOfWork _unitOfWork<span class="token punctuation">;</span>

    <span class="token keyword">public</span> <span class="token function">PublishContentCommandHandler</span><span class="token punctuation">(</span>
        IContentRepository repository<span class="token punctuation">,</span>
        ICurrentUserService currentUser<span class="token punctuation">,</span>
        IUnitOfWork unitOfWork<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        _repository <span class="token operator">=</span> repository<span class="token punctuation">;</span>
        _currentUser <span class="token operator">=</span> currentUser<span class="token punctuation">;</span>
        _unitOfWork <span class="token operator">=</span> unitOfWork<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token keyword">async</span> Task<span class="token operator">&lt;</span>Result<span class="token operator">&gt;</span> <span class="token function">Handle</span><span class="token punctuation">(</span>
        PublishContentCommand request<span class="token punctuation">,</span> 
        CancellationToken cancellationToken<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token comment">// 1. Get entity</span>
        <span class="token keyword">var</span> content <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetByIdAsync</span><span class="token punctuation">(</span>request<span class="token punctuation">.</span>ContentId<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span>content <span class="token operator">==</span> <span class="token keyword">null</span><span class="token punctuation">)</span>
            <span class="token keyword">return</span> Result<span class="token punctuation">.</span><span class="token function">Failure</span><span class="token punctuation">(</span><span class="token string">"Content not found"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// 2. Check permission (application concern)</span>
        <span class="token keyword">var</span> user <span class="token operator">=</span> <span class="token keyword">await</span> _currentUser<span class="token punctuation">.</span><span class="token function">GetCurrentUserAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span><span class="token operator">!</span>user<span class="token punctuation">.</span><span class="token function">CanPublishContent</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
            <span class="token keyword">return</span> Result<span class="token punctuation">.</span><span class="token function">Failure</span><span class="token punctuation">(</span><span class="token string">"No permission to publish"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// 3. Call domain logic</span>
        <span class="token keyword">try</span>
        <span class="token punctuation">{</span>
            content<span class="token punctuation">.</span><span class="token function">MarkAsPublished</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// ← Domain logic!</span>
        <span class="token punctuation">}</span>
        <span class="token keyword">catch</span> <span class="token punctuation">(</span><span class="token class-name">InvalidOperationException</span> ex<span class="token punctuation">)</span>
        <span class="token punctuation">{</span>
            <span class="token keyword">return</span> Result<span class="token punctuation">.</span><span class="token function">Failure</span><span class="token punctuation">(</span>ex<span class="token punctuation">.</span>Message<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token punctuation">}</span>

        <span class="token comment">// 4. Save</span>
        <span class="token keyword">await</span> _unitOfWork<span class="token punctuation">.</span><span class="token function">SaveChangesAsync</span><span class="token punctuation">(</span>cancellationToken<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token comment">// → Domain events will be dispatched here</span>

        <span class="token comment">// 5. Return</span>
        <span class="token keyword">return</span> Result<span class="token punctuation">.</span><span class="token function">Success</span><span class="token punctuation">(</span><span class="token string">"Content published successfully"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="query-handler-example">8.5. Query Handler Example</h3>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Query</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">GetContentQuery</span> <span class="token punctuation">:</span> IRequest<span class="token operator">&lt;</span>ContentDto<span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> Guid ContentId <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// DTO (Data Transfer Object)</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">ContentDto</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> Guid Id <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Title <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">string</span> Status <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">int</span> SentenceCount <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token keyword">double</span> ProcessingProgress <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// Handler</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">GetContentQueryHandler</span> 
    <span class="token punctuation">:</span> IRequestHandler<span class="token operator">&lt;</span>GetContentQuery<span class="token punctuation">,</span> ContentDto<span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token keyword">private</span> <span class="token keyword">readonly</span> IContentRepository _repository<span class="token punctuation">;</span>

    <span class="token keyword">public</span> <span class="token keyword">async</span> Task<span class="token operator">&lt;</span>ContentDto<span class="token operator">&gt;</span> <span class="token function">Handle</span><span class="token punctuation">(</span>
        GetContentQuery request<span class="token punctuation">,</span> 
        CancellationToken cancellationToken<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">var</span> content <span class="token operator">=</span> <span class="token keyword">await</span> _repository<span class="token punctuation">.</span><span class="token function">GetByIdAsync</span><span class="token punctuation">(</span>request<span class="token punctuation">.</span>ContentId<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span>content <span class="token operator">==</span> <span class="token keyword">null</span><span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">NotFoundException</span><span class="token punctuation">(</span><span class="token string">"Content not found"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// Map to DTO</span>
        <span class="token keyword">return</span> <span class="token keyword">new</span> <span class="token class-name">ContentDto</span>
        <span class="token punctuation">{</span>
            Id <span class="token operator">=</span> content<span class="token punctuation">.</span>Id<span class="token punctuation">,</span>
            Title <span class="token operator">=</span> content<span class="token punctuation">.</span>Title<span class="token punctuation">,</span>
            Status <span class="token operator">=</span> content<span class="token punctuation">.</span>Status<span class="token punctuation">.</span><span class="token function">ToString</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
            SentenceCount <span class="token operator">=</span> content<span class="token punctuation">.</span><span class="token function">GetSentenceCount</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
            ProcessingProgress <span class="token operator">=</span> content<span class="token punctuation">.</span><span class="token function">GetOverallProgress</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
        <span class="token punctuation">}</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="event-handler-example">8.6. Event Handler Example</h3>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">ContentPublishedEventHandler</span> 
    <span class="token punctuation">:</span> INotificationHandler<span class="token operator">&lt;</span>ContentPublishedEvent<span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token keyword">private</span> <span class="token keyword">readonly</span> IEmailService _emailService<span class="token punctuation">;</span>
    <span class="token keyword">private</span> <span class="token keyword">readonly</span> INotificationRepository _notificationRepository<span class="token punctuation">;</span>
    <span class="token keyword">private</span> <span class="token keyword">readonly</span> ISearchService _searchService<span class="token punctuation">;</span>
    <span class="token keyword">private</span> <span class="token keyword">readonly</span> ICacheService _cache<span class="token punctuation">;</span>

    <span class="token keyword">public</span> <span class="token keyword">async</span> Task <span class="token function">Handle</span><span class="token punctuation">(</span>
        ContentPublishedEvent notification<span class="token punctuation">,</span> 
        CancellationToken cancellationToken<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token comment">// 1. Send notifications to subscribers</span>
        <span class="token keyword">await</span> _emailService<span class="token punctuation">.</span><span class="token function">NotifySubscribers</span><span class="token punctuation">(</span>
            notification<span class="token punctuation">.</span>ContentId<span class="token punctuation">,</span>
            notification<span class="token punctuation">.</span>Title
        <span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// 2. Create in-app notifications</span>
        <span class="token keyword">var</span> notification <span class="token operator">=</span> Notification<span class="token punctuation">.</span><span class="token function">Create</span><span class="token punctuation">(</span>
            title<span class="token punctuation">:</span> <span class="token string">"New content published"</span><span class="token punctuation">,</span>
            message<span class="token punctuation">:</span> $<span class="token string">"Check out: {notification.Title}"</span><span class="token punctuation">,</span>
            contentId<span class="token punctuation">:</span> notification<span class="token punctuation">.</span>ContentId
        <span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">await</span> _notificationRepository<span class="token punctuation">.</span><span class="token function">AddAsync</span><span class="token punctuation">(</span>notification<span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// 3. Index to search engine</span>
        <span class="token keyword">await</span> _searchService<span class="token punctuation">.</span><span class="token function">IndexContent</span><span class="token punctuation">(</span>notification<span class="token punctuation">.</span>ContentId<span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// 4. Invalidate cache</span>
        <span class="token keyword">await</span> _cache<span class="token punctuation">.</span><span class="token function">RemoveAsync</span><span class="token punctuation">(</span>$<span class="token string">"content:{notification.ContentId}"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">await</span> _cache<span class="token punctuation">.</span><span class="token function">RemoveAsync</span><span class="token punctuation">(</span><span class="token string">"contents:list"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// 5. Update statistics</span>
        <span class="token comment">// ...</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="validation-pipeline">8.7. Validation Pipeline</h3>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// MediatR Pipeline Behavior</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">ValidationBehavior</span><span class="token operator">&lt;</span>TRequest<span class="token punctuation">,</span> TResponse<span class="token operator">&gt;</span> 
    <span class="token punctuation">:</span> IPipelineBehavior<span class="token operator">&lt;</span>TRequest<span class="token punctuation">,</span> TResponse<span class="token operator">&gt;</span>
    <span class="token keyword">where</span> TRequest <span class="token punctuation">:</span> IRequest<span class="token operator">&lt;</span>TResponse<span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token keyword">private</span> <span class="token keyword">readonly</span> IEnumerable<span class="token operator">&lt;</span>IValidator<span class="token operator">&lt;</span>TRequest<span class="token operator">&gt;</span><span class="token operator">&gt;</span> _validators<span class="token punctuation">;</span>

    <span class="token keyword">public</span> <span class="token function">ValidationBehavior</span><span class="token punctuation">(</span>IEnumerable<span class="token operator">&lt;</span>IValidator<span class="token operator">&lt;</span>TRequest<span class="token operator">&gt;</span><span class="token operator">&gt;</span> validators<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        _validators <span class="token operator">=</span> validators<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token keyword">async</span> Task<span class="token operator">&lt;</span>TResponse<span class="token operator">&gt;</span> <span class="token function">Handle</span><span class="token punctuation">(</span>
        TRequest request<span class="token punctuation">,</span>
        RequestHandlerDelegate<span class="token operator">&lt;</span>TResponse<span class="token operator">&gt;</span> next<span class="token punctuation">,</span>
        CancellationToken cancellationToken<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token comment">// Validate</span>
        <span class="token keyword">var</span> context <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">ValidationContext</span><span class="token operator">&lt;</span>TRequest<span class="token operator">&gt;</span><span class="token punctuation">(</span>request<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">var</span> validationResults <span class="token operator">=</span> <span class="token keyword">await</span> Task<span class="token punctuation">.</span><span class="token function">WhenAll</span><span class="token punctuation">(</span>
            _validators<span class="token punctuation">.</span><span class="token function">Select</span><span class="token punctuation">(</span>v <span class="token operator">=</span><span class="token operator">&gt;</span> v<span class="token punctuation">.</span><span class="token function">ValidateAsync</span><span class="token punctuation">(</span>context<span class="token punctuation">,</span> cancellationToken<span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token keyword">var</span> failures <span class="token operator">=</span> validationResults
            <span class="token punctuation">.</span><span class="token function">SelectMany</span><span class="token punctuation">(</span>r <span class="token operator">=</span><span class="token operator">&gt;</span> r<span class="token punctuation">.</span>Errors<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">Where</span><span class="token punctuation">(</span>f <span class="token operator">=</span><span class="token operator">&gt;</span> f <span class="token operator">!=</span> <span class="token keyword">null</span><span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">ToList</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token keyword">if</span> <span class="token punctuation">(</span>failures<span class="token punctuation">.</span><span class="token function">Any</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
            <span class="token keyword">throw</span> <span class="token keyword">new</span> <span class="token class-name">ValidationException</span><span class="token punctuation">(</span>failures<span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// Continue pipeline</span>
        <span class="token keyword">return</span> <span class="token keyword">await</span> <span class="token function">next</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// Registration in DI</span>
services<span class="token punctuation">.</span><span class="token function">AddMediatR</span><span class="token punctuation">(</span>cfg <span class="token operator">=</span><span class="token operator">&gt;</span> <span class="token punctuation">{</span>
    cfg<span class="token punctuation">.</span><span class="token function">RegisterServicesFromAssembly</span><span class="token punctuation">(</span>Assembly<span class="token punctuation">.</span><span class="token function">GetExecutingAssembly</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    cfg<span class="token punctuation">.</span><span class="token function">AddBehavior</span><span class="token punctuation">(</span><span class="token keyword">typeof</span><span class="token punctuation">(</span>IPipelineBehavior<span class="token operator">&lt;</span><span class="token punctuation">,</span><span class="token operator">&gt;</span><span class="token punctuation">)</span><span class="token punctuation">,</span> <span class="token keyword">typeof</span><span class="token punctuation">(</span>ValidationBehavior<span class="token operator">&lt;</span><span class="token punctuation">,</span><span class="token operator">&gt;</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>
<h3 id="repository-interface">8.8. Repository Interface</h3>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Generic repository</span>
<span class="token keyword">public</span> <span class="token keyword">interface</span> <span class="token class-name">IRepository</span><span class="token operator">&lt;</span>T<span class="token operator">&gt;</span> <span class="token keyword">where</span> T <span class="token punctuation">:</span> BaseEntity
<span class="token punctuation">{</span>
    Task<span class="token operator">&lt;</span>T<span class="token operator">?</span><span class="token operator">&gt;</span> <span class="token function">GetByIdAsync</span><span class="token punctuation">(</span>Guid id<span class="token punctuation">,</span> CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    Task<span class="token operator">&lt;</span>List<span class="token operator">&lt;</span>T<span class="token operator">&gt;</span><span class="token operator">&gt;</span> <span class="token function">GetAllAsync</span><span class="token punctuation">(</span>CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    Task<span class="token operator">&lt;</span>T<span class="token operator">&gt;</span> <span class="token function">AddAsync</span><span class="token punctuation">(</span>T entity<span class="token punctuation">,</span> CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    Task <span class="token function">UpdateAsync</span><span class="token punctuation">(</span>T entity<span class="token punctuation">,</span> CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    Task <span class="token function">DeleteAsync</span><span class="token punctuation">(</span>T entity<span class="token punctuation">,</span> CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>

<span class="token comment">// Specific repository với domain-specific queries</span>
<span class="token keyword">public</span> <span class="token keyword">interface</span> <span class="token class-name">IContentRepository</span> <span class="token punctuation">:</span> IRepository<span class="token operator">&lt;</span>ContentInfo<span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    Task<span class="token operator">&lt;</span>List<span class="token operator">&lt;</span>ContentInfo<span class="token operator">&gt;</span><span class="token operator">&gt;</span> <span class="token function">GetPublishedContentsAsync</span><span class="token punctuation">(</span>
        <span class="token keyword">int</span> page<span class="token punctuation">,</span> 
        <span class="token keyword">int</span> pageSize<span class="token punctuation">,</span> 
        CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    Task<span class="token operator">&lt;</span>List<span class="token operator">&lt;</span>ContentInfo<span class="token operator">&gt;</span><span class="token operator">&gt;</span> <span class="token function">GetContentsByStatusAsync</span><span class="token punctuation">(</span>
        ContentStatus status<span class="token punctuation">,</span> 
        CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    
    Task<span class="token operator">&lt;</span>ContentInfo<span class="token operator">?</span><span class="token operator">&gt;</span> <span class="token function">GetContentWithSentencesAsync</span><span class="token punctuation">(</span>
        Guid id<span class="token punctuation">,</span> 
        CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="use-case-flow">8.9. Use Case Flow</h3>
<pre><code>┌──────────────┐
│  Controller  │
│ (API Layer)  │
└──────┬───────┘
       │
       │ 1. Call
       ▼
┌─────────────────────────┐
│    Command/Query        │
│  (Application Layer)    │
└────────┬────────────────┘
         │
         │ 2. Validate
         ▼
┌─────────────────────────┐
│    Handler              │
│  (Application Layer)    │
└────┬────────────────┬───┘
     │                │
     │ 3. Get         │ 4. Call domain
     ▼                ▼
┌──────────┐    ┌──────────────┐
│Repository│    │   Domain     │
│  (Infra) │    │   Entity     │
└──────────┘    └──────┬───────┘
                       │
                       │ 5. Raise events
                       ▼
                ┌──────────────┐
                │Domain Events │
                └──────┬───────┘
                       │
                       │ 6. Dispatch
                       ▼
                ┌──────────────┐
                │Event Handlers│
                └──────────────┘
</code></pre>
<hr>
<h2 id="bước-tiếp-theo---infrastructure-layer">9. Bước tiếp theo - Infrastructure Layer</h2>
<h3 id="infrastructure-layer-là-gì">9.1. Infrastructure Layer là gì?</h3>
<p><strong>Vai trò:</strong></p>
<ul>
<li>Implement interfaces từ Application</li>
<li>Database access (EF Core)</li>
<li>External services (Email, SMS, Cloud,…)</li>
<li>File storage</li>
<li>Caching</li>
<li>Logging</li>
</ul>
<h3 id="cấu-trúc-infrastructure-layer">9.2. Cấu trúc Infrastructure Layer</h3>
<pre><code>KotobaOS.Infrastructure/
├── Persistence/
│   ├── ApplicationDbContext.cs
│   ├── Configurations/          # EF Core configurations
│   │   ├── UserConfiguration.cs
│   │   ├── ContentConfiguration.cs
│   │   └── ...
│   ├── Repositories/
│   │   ├── Repository.cs       # Generic repo
│   │   ├── UserRepository.cs
│   │   ├── ContentRepository.cs
│   │   └── ...
│   ├── Interceptors/
│   │   ├── AuditableEntityInterceptor.cs
│   │   └── DomainEventDispatcherInterceptor.cs
│   └── Migrations/
│
├── Services/
│   ├── EmailService.cs
│   ├── SmsService.cs
│   ├── FileStorageService.cs
│   ├── CacheService.cs
│   └── CurrentUserService.cs
│
├── AI/
│   ├── OpenAiService.cs
│   ├── ClaudeService.cs
│   └── AiService.cs
│
└── DependencyInjection.cs
</code></pre>
<h3 id="ef-core-dbcontext">9.3. EF Core DbContext</h3>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">ApplicationDbContext</span> <span class="token punctuation">:</span> DbContext
<span class="token punctuation">{</span>
    <span class="token comment">// DbSets</span>
    <span class="token keyword">public</span> DbSet<span class="token operator">&lt;</span>User<span class="token operator">&gt;</span> Users <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> DbSet<span class="token operator">&lt;</span>UserProfile<span class="token operator">&gt;</span> UserProfiles <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> DbSet<span class="token operator">&lt;</span>ContentInfo<span class="token operator">&gt;</span> Contents <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> DbSet<span class="token operator">&lt;</span>ContentSentence<span class="token operator">&gt;</span> ContentSentences <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> DbSet<span class="token operator">&lt;</span>AiProvider<span class="token operator">&gt;</span> AiProviders <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> DbSet<span class="token operator">&lt;</span>AuditLog<span class="token operator">&gt;</span> AuditLogs <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token function">ApplicationDbContext</span><span class="token punctuation">(</span>DbContextOptions<span class="token operator">&lt;</span>ApplicationDbContext<span class="token operator">&gt;</span> options<span class="token punctuation">)</span>
        <span class="token punctuation">:</span> <span class="token keyword">base</span><span class="token punctuation">(</span>options<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">protected</span> <span class="token keyword">override</span> <span class="token keyword">void</span> <span class="token function">OnModelCreating</span><span class="token punctuation">(</span>ModelBuilder modelBuilder<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">base</span><span class="token punctuation">.</span><span class="token function">OnModelCreating</span><span class="token punctuation">(</span>modelBuilder<span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// Apply all configurations</span>
        modelBuilder<span class="token punctuation">.</span><span class="token function">ApplyConfigurationsFromAssembly</span><span class="token punctuation">(</span>Assembly<span class="token punctuation">.</span><span class="token function">GetExecutingAssembly</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token keyword">override</span> <span class="token keyword">async</span> Task<span class="token operator">&lt;</span><span class="token keyword">int</span><span class="token operator">&gt;</span> <span class="token function">SaveChangesAsync</span><span class="token punctuation">(</span>
        CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token comment">// Dispatch domain events BEFORE saving</span>
        <span class="token keyword">await</span> <span class="token function">DispatchDomainEventsAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// Save to database</span>
        <span class="token keyword">return</span> <span class="token keyword">await</span> <span class="token keyword">base</span><span class="token punctuation">.</span><span class="token function">SaveChangesAsync</span><span class="token punctuation">(</span>cancellationToken<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">private</span> <span class="token keyword">async</span> Task <span class="token function">DispatchDomainEventsAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">var</span> domainEntities <span class="token operator">=</span> ChangeTracker
            <span class="token punctuation">.</span><span class="token generic-method function">Entries<span class="token punctuation">&lt;</span>BaseEntity<span class="token punctuation">&gt;</span></span><span class="token punctuation">(</span><span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">Where</span><span class="token punctuation">(</span>x <span class="token operator">=</span><span class="token operator">&gt;</span> x<span class="token punctuation">.</span>Entity<span class="token punctuation">.</span>DomainEvents<span class="token punctuation">.</span><span class="token function">Any</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">Select</span><span class="token punctuation">(</span>x <span class="token operator">=</span><span class="token operator">&gt;</span> x<span class="token punctuation">.</span>Entity<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">ToList</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token keyword">var</span> domainEvents <span class="token operator">=</span> domainEntities
            <span class="token punctuation">.</span><span class="token function">SelectMany</span><span class="token punctuation">(</span>x <span class="token operator">=</span><span class="token operator">&gt;</span> x<span class="token punctuation">.</span>DomainEvents<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">ToList</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        domainEntities<span class="token punctuation">.</span><span class="token function">ForEach</span><span class="token punctuation">(</span>entity <span class="token operator">=</span><span class="token operator">&gt;</span> entity<span class="token punctuation">.</span><span class="token function">ClearDomainEvents</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token keyword">foreach</span> <span class="token punctuation">(</span><span class="token keyword">var</span> domainEvent <span class="token keyword">in</span> domainEvents<span class="token punctuation">)</span>
        <span class="token punctuation">{</span>
            <span class="token keyword">await</span> _mediator<span class="token punctuation">.</span><span class="token function">Publish</span><span class="token punctuation">(</span>domainEvent<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token punctuation">}</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="entity-configuration">9.4. Entity Configuration</h3>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">UserConfiguration</span> <span class="token punctuation">:</span> IEntityTypeConfiguration<span class="token operator">&lt;</span>User<span class="token operator">&gt;</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">void</span> <span class="token function">Configure</span><span class="token punctuation">(</span>EntityTypeBuilder<span class="token operator">&lt;</span>User<span class="token operator">&gt;</span> builder<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token comment">// Table</span>
        builder<span class="token punctuation">.</span><span class="token function">ToTable</span><span class="token punctuation">(</span><span class="token string">"Users"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// Primary Key</span>
        builder<span class="token punctuation">.</span><span class="token function">HasKey</span><span class="token punctuation">(</span>u <span class="token operator">=</span><span class="token operator">&gt;</span> u<span class="token punctuation">.</span>Id<span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// Properties</span>
        builder<span class="token punctuation">.</span><span class="token function">Property</span><span class="token punctuation">(</span>u <span class="token operator">=</span><span class="token operator">&gt;</span> u<span class="token punctuation">.</span>Email<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">IsRequired</span><span class="token punctuation">(</span><span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">HasMaxLength</span><span class="token punctuation">(</span><span class="token number">255</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        builder<span class="token punctuation">.</span><span class="token function">Property</span><span class="token punctuation">(</span>u <span class="token operator">=</span><span class="token operator">&gt;</span> u<span class="token punctuation">.</span>DisplayName<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">HasMaxLength</span><span class="token punctuation">(</span><span class="token number">200</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// Index</span>
        builder<span class="token punctuation">.</span><span class="token function">HasIndex</span><span class="token punctuation">(</span>u <span class="token operator">=</span><span class="token operator">&gt;</span> u<span class="token punctuation">.</span>Email<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">IsUnique</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// Relationships</span>
        builder<span class="token punctuation">.</span><span class="token function">HasOne</span><span class="token punctuation">(</span>u <span class="token operator">=</span><span class="token operator">&gt;</span> u<span class="token punctuation">.</span>Profile<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">WithOne</span><span class="token punctuation">(</span>p <span class="token operator">=</span><span class="token operator">&gt;</span> p<span class="token punctuation">.</span>User<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token generic-method function">HasForeignKey<span class="token punctuation">&lt;</span>UserProfile<span class="token punctuation">&gt;</span></span><span class="token punctuation">(</span>p <span class="token operator">=</span><span class="token operator">&gt;</span> p<span class="token punctuation">.</span>UserId<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">OnDelete</span><span class="token punctuation">(</span>DeleteBehavior<span class="token punctuation">.</span>Cascade<span class="token punctuation">)</span><span class="token punctuation">;</span>

        builder<span class="token punctuation">.</span><span class="token function">HasMany</span><span class="token punctuation">(</span>u <span class="token operator">=</span><span class="token operator">&gt;</span> u<span class="token punctuation">.</span>Authentications<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">WithOne</span><span class="token punctuation">(</span>a <span class="token operator">=</span><span class="token operator">&gt;</span> a<span class="token punctuation">.</span>User<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">HasForeignKey</span><span class="token punctuation">(</span>a <span class="token operator">=</span><span class="token operator">&gt;</span> a<span class="token punctuation">.</span>UserId<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">OnDelete</span><span class="token punctuation">(</span>DeleteBehavior<span class="token punctuation">.</span>Cascade<span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// Value conversions</span>
        builder<span class="token punctuation">.</span><span class="token function">Property</span><span class="token punctuation">(</span>u <span class="token operator">=</span><span class="token operator">&gt;</span> u<span class="token punctuation">.</span>Role<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token generic-method function">HasConversion<span class="token punctuation">&lt;</span><span class="token keyword">int</span><span class="token punctuation">&gt;</span></span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        builder<span class="token punctuation">.</span><span class="token function">Property</span><span class="token punctuation">(</span>u <span class="token operator">=</span><span class="token operator">&gt;</span> u<span class="token punctuation">.</span>Status<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token generic-method function">HasConversion<span class="token punctuation">&lt;</span><span class="token keyword">int</span><span class="token punctuation">&gt;</span></span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// Ignore domain events (not mapped to database)</span>
        builder<span class="token punctuation">.</span><span class="token function">Ignore</span><span class="token punctuation">(</span>u <span class="token operator">=</span><span class="token operator">&gt;</span> u<span class="token punctuation">.</span>DomainEvents<span class="token punctuation">)</span><span class="token punctuation">;</span>

        <span class="token comment">// Query filter (soft delete)</span>
        builder<span class="token punctuation">.</span><span class="token function">HasQueryFilter</span><span class="token punctuation">(</span>u <span class="token operator">=</span><span class="token operator">&gt;</span> <span class="token operator">!</span>u<span class="token punctuation">.</span>IsDeleted<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="repository-implementation">9.5. Repository Implementation</h3>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">Repository</span><span class="token operator">&lt;</span>T<span class="token operator">&gt;</span> <span class="token punctuation">:</span> IRepository<span class="token operator">&lt;</span>T<span class="token operator">&gt;</span> <span class="token keyword">where</span> T <span class="token punctuation">:</span> BaseEntity
<span class="token punctuation">{</span>
    <span class="token keyword">protected</span> <span class="token keyword">readonly</span> ApplicationDbContext _context<span class="token punctuation">;</span>
    <span class="token keyword">protected</span> <span class="token keyword">readonly</span> DbSet<span class="token operator">&lt;</span>T<span class="token operator">&gt;</span> _dbSet<span class="token punctuation">;</span>

    <span class="token keyword">public</span> <span class="token function">Repository</span><span class="token punctuation">(</span>ApplicationDbContext context<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        _context <span class="token operator">=</span> context<span class="token punctuation">;</span>
        _dbSet <span class="token operator">=</span> context<span class="token punctuation">.</span><span class="token generic-method function">Set<span class="token punctuation">&lt;</span>T<span class="token punctuation">&gt;</span></span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token keyword">virtual</span> <span class="token keyword">async</span> Task<span class="token operator">&lt;</span>T<span class="token operator">?</span><span class="token operator">&gt;</span> <span class="token function">GetByIdAsync</span><span class="token punctuation">(</span>
        Guid id<span class="token punctuation">,</span> 
        CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">return</span> <span class="token keyword">await</span> _dbSet<span class="token punctuation">.</span><span class="token function">FindAsync</span><span class="token punctuation">(</span><span class="token keyword">new</span> <span class="token class-name">object</span><span class="token punctuation">[</span><span class="token punctuation">]</span> <span class="token punctuation">{</span> id <span class="token punctuation">}</span><span class="token punctuation">,</span> cancellationToken<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token keyword">virtual</span> <span class="token keyword">async</span> Task<span class="token operator">&lt;</span>List<span class="token operator">&lt;</span>T<span class="token operator">&gt;</span><span class="token operator">&gt;</span> <span class="token function">GetAllAsync</span><span class="token punctuation">(</span>
        CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">return</span> <span class="token keyword">await</span> _dbSet<span class="token punctuation">.</span><span class="token function">ToListAsync</span><span class="token punctuation">(</span>cancellationToken<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token keyword">virtual</span> <span class="token keyword">async</span> Task<span class="token operator">&lt;</span>T<span class="token operator">&gt;</span> <span class="token function">AddAsync</span><span class="token punctuation">(</span>
        T entity<span class="token punctuation">,</span> 
        CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">await</span> _dbSet<span class="token punctuation">.</span><span class="token function">AddAsync</span><span class="token punctuation">(</span>entity<span class="token punctuation">,</span> cancellationToken<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">return</span> entity<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token keyword">virtual</span> Task <span class="token function">UpdateAsync</span><span class="token punctuation">(</span>
        T entity<span class="token punctuation">,</span> 
        CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        _dbSet<span class="token punctuation">.</span><span class="token function">Update</span><span class="token punctuation">(</span>entity<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">return</span> Task<span class="token punctuation">.</span>CompletedTask<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token keyword">virtual</span> Task <span class="token function">DeleteAsync</span><span class="token punctuation">(</span>
        T entity<span class="token punctuation">,</span> 
        CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        entity<span class="token punctuation">.</span><span class="token function">MarkAsDeleted</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span> <span class="token comment">// Soft delete</span>
        _dbSet<span class="token punctuation">.</span><span class="token function">Update</span><span class="token punctuation">(</span>entity<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">return</span> Task<span class="token punctuation">.</span>CompletedTask<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// Specific repository</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">ContentRepository</span> <span class="token punctuation">:</span> Repository<span class="token operator">&lt;</span>ContentInfo<span class="token operator">&gt;</span><span class="token punctuation">,</span> IContentRepository
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token function">ContentRepository</span><span class="token punctuation">(</span>ApplicationDbContext context<span class="token punctuation">)</span> <span class="token punctuation">:</span> <span class="token keyword">base</span><span class="token punctuation">(</span>context<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token keyword">async</span> Task<span class="token operator">&lt;</span>List<span class="token operator">&lt;</span>ContentInfo<span class="token operator">&gt;</span><span class="token operator">&gt;</span> <span class="token function">GetPublishedContentsAsync</span><span class="token punctuation">(</span>
        <span class="token keyword">int</span> page<span class="token punctuation">,</span> 
        <span class="token keyword">int</span> pageSize<span class="token punctuation">,</span> 
        CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">return</span> <span class="token keyword">await</span> _dbSet
            <span class="token punctuation">.</span><span class="token function">Where</span><span class="token punctuation">(</span>c <span class="token operator">=</span><span class="token operator">&gt;</span> c<span class="token punctuation">.</span>Status <span class="token operator">==</span> ContentStatus<span class="token punctuation">.</span>Published<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">OrderByDescending</span><span class="token punctuation">(</span>c <span class="token operator">=</span><span class="token operator">&gt;</span> c<span class="token punctuation">.</span>PublishedAt<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">Skip</span><span class="token punctuation">(</span><span class="token punctuation">(</span>page <span class="token operator">-</span> <span class="token number">1</span><span class="token punctuation">)</span> <span class="token operator">*</span> pageSize<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">Take</span><span class="token punctuation">(</span>pageSize<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">ToListAsync</span><span class="token punctuation">(</span>cancellationToken<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token keyword">async</span> Task<span class="token operator">&lt;</span>ContentInfo<span class="token operator">?</span><span class="token operator">&gt;</span> <span class="token function">GetContentWithSentencesAsync</span><span class="token punctuation">(</span>
        Guid id<span class="token punctuation">,</span> 
        CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">return</span> <span class="token keyword">await</span> _dbSet
            <span class="token punctuation">.</span><span class="token function">Include</span><span class="token punctuation">(</span>c <span class="token operator">=</span><span class="token operator">&gt;</span> c<span class="token punctuation">.</span>Sentences<span class="token punctuation">.</span><span class="token function">OrderBy</span><span class="token punctuation">(</span>s <span class="token operator">=</span><span class="token operator">&gt;</span> s<span class="token punctuation">.</span>SentenceOrder<span class="token punctuation">)</span><span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">Include</span><span class="token punctuation">(</span>c <span class="token operator">=</span><span class="token operator">&gt;</span> c<span class="token punctuation">.</span>Sections<span class="token punctuation">)</span>
            <span class="token punctuation">.</span><span class="token function">FirstOrDefaultAsync</span><span class="token punctuation">(</span>c <span class="token operator">=</span><span class="token operator">&gt;</span> c<span class="token punctuation">.</span>Id <span class="token operator">==</span> id<span class="token punctuation">,</span> cancellationToken<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="interceptors">9.6. Interceptors</h3>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Auto update CreatedAt, UpdatedAt</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">AuditableEntityInterceptor</span> <span class="token punctuation">:</span> SaveChangesInterceptor
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token keyword">override</span> InterceptionResult<span class="token operator">&lt;</span><span class="token keyword">int</span><span class="token operator">&gt;</span> <span class="token function">SavingChanges</span><span class="token punctuation">(</span>
        DbContextEventData eventData<span class="token punctuation">,</span>
        InterceptionResult<span class="token operator">&lt;</span><span class="token keyword">int</span><span class="token operator">&gt;</span> result<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token function">UpdateAuditableEntities</span><span class="token punctuation">(</span>eventData<span class="token punctuation">.</span>Context<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">return</span> <span class="token keyword">base</span><span class="token punctuation">.</span><span class="token function">SavingChanges</span><span class="token punctuation">(</span>eventData<span class="token punctuation">,</span> result<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">public</span> <span class="token keyword">override</span> ValueTask<span class="token operator">&lt;</span>InterceptionResult<span class="token operator">&lt;</span><span class="token keyword">int</span><span class="token operator">&gt;</span><span class="token operator">&gt;</span> <span class="token function">SavingChangesAsync</span><span class="token punctuation">(</span>
        DbContextEventData eventData<span class="token punctuation">,</span>
        InterceptionResult<span class="token operator">&lt;</span><span class="token keyword">int</span><span class="token operator">&gt;</span> result<span class="token punctuation">,</span>
        CancellationToken cancellationToken <span class="token operator">=</span> <span class="token keyword">default</span><span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token function">UpdateAuditableEntities</span><span class="token punctuation">(</span>eventData<span class="token punctuation">.</span>Context<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">return</span> <span class="token keyword">base</span><span class="token punctuation">.</span><span class="token function">SavingChangesAsync</span><span class="token punctuation">(</span>eventData<span class="token punctuation">,</span> result<span class="token punctuation">,</span> cancellationToken<span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span>

    <span class="token keyword">private</span> <span class="token keyword">void</span> <span class="token function">UpdateAuditableEntities</span><span class="token punctuation">(</span>DbContext<span class="token operator">?</span> context<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">if</span> <span class="token punctuation">(</span>context <span class="token operator">==</span> <span class="token keyword">null</span><span class="token punctuation">)</span> <span class="token keyword">return</span><span class="token punctuation">;</span>

        <span class="token keyword">foreach</span> <span class="token punctuation">(</span><span class="token keyword">var</span> entry <span class="token keyword">in</span> context<span class="token punctuation">.</span>ChangeTracker<span class="token punctuation">.</span><span class="token generic-method function">Entries<span class="token punctuation">&lt;</span>BaseEntity<span class="token punctuation">&gt;</span></span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">)</span>
        <span class="token punctuation">{</span>
            <span class="token keyword">if</span> <span class="token punctuation">(</span>entry<span class="token punctuation">.</span>State <span class="token operator">==</span> EntityState<span class="token punctuation">.</span>Added<span class="token punctuation">)</span>
            <span class="token punctuation">{</span>
                entry<span class="token punctuation">.</span>Entity<span class="token punctuation">.</span>CreatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
            <span class="token punctuation">}</span>

            <span class="token keyword">if</span> <span class="token punctuation">(</span>entry<span class="token punctuation">.</span>State <span class="token operator">==</span> EntityState<span class="token punctuation">.</span>Modified<span class="token punctuation">)</span>
            <span class="token punctuation">{</span>
                entry<span class="token punctuation">.</span>Entity<span class="token punctuation">.</span>UpdatedAt <span class="token operator">=</span> DateTime<span class="token punctuation">.</span>UtcNow<span class="token punctuation">;</span>
            <span class="token punctuation">}</span>
        <span class="token punctuation">}</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<h3 id="migration-strategy">9.7. Migration Strategy</h3>
<pre class=" language-bash"><code class="prism  language-bash"><span class="token comment"># Create migration</span>
dotnet ef migrations add InitialCreate --project KotobaOS.Infrastructure --startup-project KotobaOS.API

<span class="token comment"># Update database</span>
dotnet ef database update --project KotobaOS.Infrastructure --startup-project KotobaOS.API

<span class="token comment"># Remove last migration</span>
dotnet ef migrations remove --project KotobaOS.Infrastructure --startup-project KotobaOS.API

<span class="token comment"># Generate SQL script</span>
dotnet ef migrations script --project KotobaOS.Infrastructure --startup-project KotobaOS.API --output migration.sql
</code></pre>
<h3 id="external-services">9.8. External Services</h3>
<pre class=" language-csharp"><code class="prism  language-csharp"><span class="token comment">// Email service</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">EmailService</span> <span class="token punctuation">:</span> IEmailService
<span class="token punctuation">{</span>
    <span class="token keyword">private</span> <span class="token keyword">readonly</span> IConfiguration _configuration<span class="token punctuation">;</span>
    <span class="token keyword">private</span> <span class="token keyword">readonly</span> ILogger<span class="token operator">&lt;</span>EmailService<span class="token operator">&gt;</span> _logger<span class="token punctuation">;</span>

    <span class="token keyword">public</span> <span class="token keyword">async</span> Task <span class="token function">SendVerificationEmailAsync</span><span class="token punctuation">(</span><span class="token keyword">string</span> email<span class="token punctuation">,</span> <span class="token keyword">string</span> token<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">var</span> smtpHost <span class="token operator">=</span> _configuration<span class="token punctuation">[</span><span class="token string">"Email:Smtp:Host"</span><span class="token punctuation">]</span><span class="token punctuation">;</span>
        <span class="token keyword">var</span> smtpPort <span class="token operator">=</span> <span class="token keyword">int</span><span class="token punctuation">.</span><span class="token function">Parse</span><span class="token punctuation">(</span>_configuration<span class="token punctuation">[</span><span class="token string">"Email:Smtp:Port"</span><span class="token punctuation">]</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        <span class="token keyword">using</span> <span class="token keyword">var</span> client <span class="token operator">=</span> <span class="token keyword">new</span> <span class="token class-name">SmtpClient</span><span class="token punctuation">(</span>smtpHost<span class="token punctuation">,</span> smtpPort<span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token comment">// Send email...</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token comment">// AI Service</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">AiService</span> <span class="token punctuation">:</span> IAiService
<span class="token punctuation">{</span>
    <span class="token keyword">private</span> <span class="token keyword">readonly</span> HttpClient _httpClient<span class="token punctuation">;</span>
    <span class="token keyword">private</span> <span class="token keyword">readonly</span> IAiApiKeyRepository _apiKeyRepository<span class="token punctuation">;</span>

    <span class="token keyword">public</span> <span class="token keyword">async</span> Task<span class="token operator">&lt;</span><span class="token keyword">string</span><span class="token operator">&gt;</span> <span class="token function">TranslateAsync</span><span class="token punctuation">(</span><span class="token keyword">string</span> text<span class="token punctuation">)</span>
    <span class="token punctuation">{</span>
        <span class="token keyword">var</span> apiKey <span class="token operator">=</span> <span class="token keyword">await</span> _apiKeyRepository<span class="token punctuation">.</span><span class="token function">GetRandomActiveKeyAsync</span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        _httpClient<span class="token punctuation">.</span>DefaultRequestHeaders<span class="token punctuation">.</span>Authorization <span class="token operator">=</span> 
            <span class="token keyword">new</span> <span class="token class-name">AuthenticationHeaderValue</span><span class="token punctuation">(</span><span class="token string">"Bearer"</span><span class="token punctuation">,</span> apiKey<span class="token punctuation">.</span>DecryptedKey<span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        <span class="token keyword">var</span> response <span class="token operator">=</span> <span class="token keyword">await</span> _httpClient<span class="token punctuation">.</span><span class="token function">PostAsJsonAsync</span><span class="token punctuation">(</span><span class="token string">"/v1/chat/completions"</span><span class="token punctuation">,</span> <span class="token keyword">new</span>
        <span class="token punctuation">{</span>
            model <span class="token operator">=</span> <span class="token string">"gpt-3.5-turbo"</span><span class="token punctuation">,</span>
            messages <span class="token operator">=</span> <span class="token keyword">new</span><span class="token punctuation">[</span><span class="token punctuation">]</span>
            <span class="token punctuation">{</span>
                <span class="token keyword">new</span> <span class="token punctuation">{</span> role <span class="token operator">=</span> <span class="token string">"user"</span><span class="token punctuation">,</span> content <span class="token operator">=</span> $<span class="token string">"Translate to Vietnamese: {text}"</span> <span class="token punctuation">}</span>
            <span class="token punctuation">}</span>
        <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        <span class="token keyword">var</span> result <span class="token operator">=</span> <span class="token keyword">await</span> response<span class="token punctuation">.</span>Content<span class="token punctuation">.</span><span class="token generic-method function">ReadFromJsonAsync<span class="token punctuation">&lt;</span>OpenAiResponse<span class="token punctuation">&gt;</span></span><span class="token punctuation">(</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token keyword">return</span> result<span class="token punctuation">.</span>Choices<span class="token punctuation">[</span><span class="token number">0</span><span class="token punctuation">]</span><span class="token punctuation">.</span>Message<span class="token punctuation">.</span>Content<span class="token punctuation">;</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<h2 id="best-practices-checklist">10. Best Practices Checklist</h2>
<h3 id="domain-layer">10.1. Domain Layer</h3>
<pre class=" language-markdown"><code class="prism  language-markdown">✅ Entity Design
□ Private constructors + Factory methods
□ Private setters cho business-critical properties
□ Validation trong Factory methods
□ Business logic trong entity methods
□ Domain events cho side effects
□ Rich models (không phải anemic)
□ Clear aggregate boundaries

✅ Encapsulation
□ Không expose collections trực tiếp
□ Methods để add/remove items
□ State changes qua methods, không qua setters
□ Invariants được protect

✅ Naming
□ Methods: Verbs (UpdateTitle, MarkAsPublished)
□ Properties: Nouns (Title, Status)
□ Booleans: Is/Has/Can (IsPublished, HasSentences)
□ Clear, self-documenting

✅ Testing
□ Unit tests cho business logic
□ Test edge cases
□ Test invariants
□ Test state transitions
</code></pre>
<h3 id="application-layer">10.2. Application Layer</h3>
<pre class=" language-markdown"><code class="prism  language-markdown">✅ CQRS
□ Commands vs Queries tách biệt
□ Commands có validators
□ DTOs cho responses
□ Không leak domain entities ra ngoài

✅ Handlers
□ Thin handlers (orchestration only)
□ Domain logic ở entities
□ Infrastructure logic ở services
□ Error handling proper
□ Transaction boundaries rõ ràng

✅ Events
□ Event handlers loosely coupled
□ Async processing khi có thể
□ Idempotent handlers
□ Error handling trong handlers
</code></pre>
<h3 id="infrastructure-layer">10.3. Infrastructure Layer</h3>
<pre class=" language-markdown"><code class="prism  language-markdown">✅ EF Core
□ Entity configurations riêng biệt
□ Indexes cho performance
□ Query filters cho soft delete
□ Proper relationships &amp; cascade
□ Migrations có version control

✅ Repositories
□ Interface ở Application
□ Implementation ở Infrastructure
□ Generic + Specific repositories
□ Query optimization
□ Pagination cho large datasets

✅ Performance
□ Use AsNoTracking cho read-only queries
□ Avoid N+1 queries (use Include)
□ Index frequently queried columns
□ Cache when appropriate
□ Connection pooling
</code></pre>
<hr>
<h2 id="📝-tổng-kết">📝 Tổng kết</h2>
<h3 id="bạn-đã-học-được-gì">Bạn đã học được gì?</h3>
<ol>
<li>
<p>✅ <strong>Domain Layer</strong> - Trái tim của ứng dụng</p>
<ul>
<li>BaseEntity với domain events</li>
<li>Rich domain models với business logic</li>
<li>Aggregates và boundaries</li>
<li>Value objects khi nào cần</li>
</ul>
</li>
<li>
<p>✅ <strong>User Management</strong> - Authentication &amp; Authorization</p>
<ul>
<li>User với multiple auth providers</li>
<li>Role-based access control</li>
<li>Content progress tracking</li>
<li>Subscription management</li>
</ul>
</li>
<li>
<p>✅ <strong>Content Management</strong> - Core business</p>
<ul>
<li>Content workflow (Draft → Processing → Published)</li>
<li>Sentence-level AI processing</li>
<li>Statistics &amp; analytics</li>
<li>Tag system</li>
</ul>
</li>
<li>
<p>✅ <strong>AI Processing</strong> - Scalable AI integration</p>
<ul>
<li>Multi-provider support</li>
<li>Cost tracking &amp; optimization</li>
<li>Rate limiting &amp; retry logic</li>
<li>Job execution tracking</li>
</ul>
</li>
<li>
<p>✅ <strong>Domain Events</strong> - Loose coupling</p>
<ul>
<li>Event-driven architecture</li>
<li>Side effects handling</li>
<li>Scalability patterns</li>
</ul>
</li>
<li>
<p>✅ <strong>Next Steps</strong> - Application &amp; Infrastructure</p>
<ul>
<li>CQRS pattern</li>
<li>Repository pattern</li>
<li>EF Core configuration</li>
<li>External services integration</li>
</ul>
</li>
</ol>
<h3 id="mindset-của-senior-developer">Mindset của Senior Developer</h3>
<blockquote>
<p>“Code is read more often than it is written”<br>
→ Viết code cho người khác đọc, không chỉ cho máy chạy</p>
</blockquote>
<blockquote>
<p>“Make illegal states unrepresentable”<br>
→ Design sao cho không thể tạo invalid data</p>
</blockquote>
<blockquote>
<p>“Fail fast, fail loud”<br>
→ Lỗi sớm, lỗi rõ ràng, dễ debug</p>
</blockquote>
<blockquote>
<p>“Don’t repeat yourself (DRY)”<br>
→ Business logic chỉ ở 1 chỗ (domain entities)</p>
</blockquote>
<blockquote>
<p>“Single Responsibility Principle”<br>
→ Mỗi class, mỗi method làm 1 việc duy nhất</p>
</blockquote>
<hr>
<p><strong>Chúc bạn thành công! 🚀</strong></p>
<p><em>Nếu có thắc mắc, hãy quay lại đọc phần tương ứng. Domain-Driven Design là một journey, không phải destination.</em></p>

