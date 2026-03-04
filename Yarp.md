<html>
<body>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">What is YARP?</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>YARP (Yet Another Reverse Proxy)</strong> is a Microsoft-built, high-performance reverse proxy library for ASP.NET Core. Unlike standalone proxies (like Nginx or Envoy), YARP runs <em>inside</em> your .NET application, giving you full C# control over routing, middleware, and request transformation.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Where &amp; How You Use It</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">1. Installation — <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">ApiGateway.WebApi.csproj</code></h3>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">xml</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-xml" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(211, 215, 222);">&lt;</span><span class="token token" style="color: rgb(244, 123, 133);">PackageReference</span><span class="token token" style="color: rgb(244, 123, 133);"> </span><span class="token token" style="color: rgb(240, 117, 128);">Include</span><span class="token token attr-equals" style="color: rgb(211, 215, 222);">=</span><span class="token token" style="color: rgb(211, 215, 222);">"</span><span class="token token" style="color: rgb(155, 233, 99);">Yarp.ReverseProxy</span><span class="token token" style="color: rgb(211, 215, 222);">"</span><span class="token token" style="color: rgb(244, 123, 133);"> </span><span class="token token" style="color: rgb(240, 117, 128);">Version</span><span class="token token attr-equals" style="color: rgb(211, 215, 222);">=</span><span class="token token" style="color: rgb(211, 215, 222);">"</span><span class="token token" style="color: rgb(155, 233, 99);">2.3.0</span><span class="token token" style="color: rgb(211, 215, 222);">"</span><span class="token token" style="color: rgb(244, 123, 133);"> </span><span class="token token" style="color: rgb(211, 215, 222);">/&gt;</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">YARP is added as a NuGet package exclusively in the <strong>API Gateway project</strong>. Your CoreService and TenantService know nothing about YARP — they just receive forwarded HTTP requests.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">2. Registration — <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">Program.cs</code></h3>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">csharp</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-csharp" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span>builder</span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span>Services
</span></span><span><span>    </span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span class="token token" style="color: rgb(112, 184, 255);">AddReverseProxy</span><span class="token token" style="color: rgb(211, 215, 222);">(</span><span class="token token" style="color: rgb(211, 215, 222);">)</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span class="token token" style="color: rgb(112, 184, 255);">LoadFromConfig</span><span class="token token" style="color: rgb(211, 215, 222);">(</span><span>config</span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span class="token token" style="color: rgb(112, 184, 255);">GetSection</span><span class="token token" style="color: rgb(211, 215, 222);">(</span><span class="token token" style="color: rgb(155, 233, 99);">"ReverseProxy"</span><span class="token token" style="color: rgb(211, 215, 222);">)</span><span class="token token" style="color: rgb(211, 215, 222);">)</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span class="token token" style="color: rgb(112, 184, 255);">ConfigureHttpClient</span><span class="token token" style="color: rgb(211, 215, 222);">(</span><span class="token token" style="color: rgb(211, 215, 222);">(</span><span>_</span><span class="token token" style="color: rgb(211, 215, 222);">,</span><span> handler</span><span class="token token" style="color: rgb(211, 215, 222);">)</span><span> </span><span class="token token" style="color: rgb(234, 236, 240);">=&gt;</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(211, 215, 222);">{</span><span>
</span></span><span><span>        handler</span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span>SslOptions</span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span>RemoteCertificateValidationCallback </span><span class="token token" style="color: rgb(234, 236, 240);">=</span><span> </span><span class="token token" style="color: rgb(211, 215, 222);">(</span><span>_</span><span class="token token" style="color: rgb(211, 215, 222);">,</span><span> _</span><span class="token token" style="color: rgb(211, 215, 222);">,</span><span> _</span><span class="token token" style="color: rgb(211, 215, 222);">,</span><span> _</span><span class="token token" style="color: rgb(211, 215, 222);">)</span><span> </span><span class="token token" style="color: rgb(234, 236, 240);">=&gt;</span><span> </span><span class="token token" style="color: rgb(94, 237, 237);">true</span><span class="token token" style="color: rgb(211, 215, 222);">;</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(211, 215, 222);">}</span><span class="token token" style="color: rgb(211, 215, 222);">)</span><span class="token token" style="color: rgb(211, 215, 222);">;</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>What each part does:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">.AddReverseProxy()</code></strong> — Registers all YARP internal services (routing engine, load balancer, forwarder, health checks, etc.)</li>
<li class="whitespace-normal break-words pl-2"><strong><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">.LoadFromConfig(...)</code></strong> — Tells YARP to read its Routes and Clusters from <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">appsettings.json</code> under the <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">"ReverseProxy"</code> section. This is the config-driven mode (as opposed to programmatic/dynamic mode).</li>
<li class="whitespace-normal break-words pl-2"><strong><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">.ConfigureHttpClient(...)</code></strong> — Disables SSL certificate validation on the outgoing HTTP client YARP uses to call downstream services. This is a <strong>dev-only workaround</strong> since your downstream services run on self-signed localhost HTTPS certs.</li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">3. Pipeline Activation — <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">Program.cs</code></h3>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">csharp</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-csharp" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span>app</span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span class="token token" style="color: rgb(112, 184, 255);">MapReverseProxy</span><span class="token token" style="color: rgb(211, 215, 222);">(</span><span class="token token" style="color: rgb(211, 215, 222);">)</span><span class="token token" style="color: rgb(211, 215, 222);">;</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">This single line wires YARP into the ASP.NET Core request pipeline as a <strong>terminal middleware</strong>. Any request that matches a YARP route gets forwarded to the destination; anything that doesn't match falls through to your own endpoints (like <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">/gateway/health</code>).</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">4. Routing Configuration — <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">appsettings.Development.json</code></h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">This is the heart of your YARP setup:</p>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">json</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-json" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(244, 123, 133);">"ReverseProxy"</span><span class="token token" style="color: rgb(234, 236, 240);">:</span><span> </span><span class="token token" style="color: rgb(211, 215, 222);">{</span><span>
</span></span><span><span>  </span><span class="token token" style="color: rgb(244, 123, 133);">"Routes"</span><span class="token token" style="color: rgb(234, 236, 240);">:</span><span> </span><span class="token token" style="color: rgb(211, 215, 222);">{</span><span> ... </span><span class="token token" style="color: rgb(211, 215, 222);">}</span><span class="token token" style="color: rgb(211, 215, 222);">,</span><span>
</span></span><span><span>  </span><span class="token token" style="color: rgb(244, 123, 133);">"Clusters"</span><span class="token token" style="color: rgb(234, 236, 240);">:</span><span> </span><span class="token token" style="color: rgb(211, 215, 222);">{</span><span> ... </span><span class="token token" style="color: rgb(211, 215, 222);">}</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(211, 215, 222);">}</span></span></code></pre></div></div>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Routes — What gets proxied and where</h4>
<div class="overflow-x-auto w-full px-2 mb-6">
Route Name | Path Pattern | Destination Cluster
-- | -- | --
core-route | /api/auth/{**catch-all} | core-cluster
core-platform-route | /api/platform/{**catch-all} | core-cluster
core-tenant-route | /api/tenant/{**catch-all} | core-cluster
tenant-route | /api/{**catch-all} | tenant-cluster

</div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">The Gateway Secret Pattern</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">A subtle but important design in your setup:</p>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">csharp</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-csharp" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span>context</span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span>Request</span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span>Headers</span><span class="token token" style="color: rgb(211, 215, 222);">[</span><span class="token token" style="color: rgb(155, 233, 99);">"X-Gateway-Secret"</span><span class="token token" style="color: rgb(211, 215, 222);">]</span><span> </span><span class="token token" style="color: rgb(234, 236, 240);">=</span><span> secret</span><span class="token token" style="color: rgb(211, 215, 222);">;</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Every request YARP forwards carries this secret header. Your downstream services (CoreService, TenantService) are intended to <strong>reject any request that doesn't carry this header</strong>, preventing someone from bypassing the gateway and hitting the services directly. This is the "internal trust" model — downstream services trust the gateway's headers (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">X-User-Id</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">X-Tenant-Id</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">X-User-Role</code>) because only the gateway knows the secret.</p><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">2. 🔀 What Things to Add/Change in Other Services When Adding YARP</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">When you add YARP (API Gateway), your downstream services (CoreService, TenantService) need these changes:</p>
<div class="overflow-x-auto w-full px-2 mb-6">
What | Why
-- | --
Add GatewayAuthMiddleware | Reject requests that didn't come through the gateway (check X-Gateway-Secret header)
Add GatewaySecret in appsettings | The shared secret between gateway and services
Remove direct JWT validation from some flows | Gateway now validates JWT once; services trust X-User-Id, X-Tenant-Id, X-User-Role headers instead
Read user identity from X- headers | Instead of reading from JWT claims directly
Remove public-facing Swagger servers | Or add gateway URL as the Swagger server
Keep JWT validation still for UseAuthentication() | Because your services still call UseAuthentication() to populate context.User from the forwarded headers

</div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">In your CoreService <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">GatewayAuthMiddleware</code>:</p><!--EndFragment-->
</body>
</html>



### API Gateway Middleware Pipeline (in order)
```
Incoming Request
       ↓
1. GlobalExceptionMiddleware     ← wraps EVERYTHING in try/catch → returns 500 JSON if crash
       ↓
2. Swagger middleware            ← serves swagger UI (skips below for /swagger paths)
       ↓
3. UseCors                       ← adds CORS headers (allows frontend origin)
       ↓
4. RateLimitingMiddleware        ← counts requests per IP/tenant, returns 429 if too many
       ↓
5. UseAuthentication             ← registers JWT handler (doesn't validate yet, just registers)
       ↓
6. JwtForwardingMiddleware       ← validates JWT Bearer token → forwards X- headers → or 401
       ↓
7. TenantResolutionMiddleware    ← blocks tenant-scoped routes if no X-Tenant-Id header
       ↓
8. UseAuthorization              ← enforces [Authorize] attributes
       ↓
9. MapReverseProxy (YARP)        ← routes request to CoreService or TenantService
       ↓
   Downstream Service
```

---

### CoreService Middleware Pipeline (in order)
```
Incoming Request (from Gateway)
       ↓
1. GlobalExceptionMiddleware     ← catch all unhandled exceptions → 500 JSON
       ↓
2. UseAuthentication             ← decodes JWT (gateway still sends JWT in original header)
       ↓
3. GatewayAuthMiddleware         ← checks X-Gateway-Secret header → 403 if direct access
       ↓
4. TenantGuardMiddleware         ← checks if tenant is active/not deleted/verified
       ↓
5. SubscriptionValidationMiddleware ← checks if tenant subscription is not expired
       ↓
6. EmailAuthorizationMiddleware  ← checks DB: does this user have permission for this endpoint?
       ↓
7. UseAuthorization              ← enforces [Authorize] attribute
       ↓
   Controller Action
```


### Visual Request Flow (Complete End-to-End)
```
Browser/Client
    │
    │  POST /api/auth/login  (no token needed)
    ▼
API Gateway
    ├─ GlobalException catches any crash
    ├─ RateLimiting: under limit? ✅
    ├─ JwtForwarding: public path → skip JWT check
    └─ YARP routes → CoreService:7050/api/auth/login
                          │
                          ├─ GlobalException
                          ├─ GatewayAuthMiddleware: secret OK ✅
                          └─ Controller: Login() → returns JWT token
    
    ◄── JWT token returned to client

    │  GET /api/employees  (with Bearer token)
    ▼
API Gateway
    ├─ RateLimiting ✅
    ├─ JwtForwarding: validates JWT → extracts userId/tenantId/role
    │                 → sets X-User-Id, X-Tenant-Id, X-User-Role headers
    ├─ TenantResolution: X-Tenant-Id present ✅
    └─ YARP routes → TenantService:7068/api/employees
                          │
                          ├─ GlobalException
                          ├─ GatewayAuthMiddleware: secret OK ✅
                          ├─ TenantGuard: tenant active ✅
                          ├─ SubscriptionValidation: not expired ✅
                          ├─ EmailAuthorization: has permission ✅
                          └─ Controller: GetEmployees() → 200 OK