<html>
<body>
<!--StartFragment--><h2>🏷️  브랜치 전략</h2>
<ul>
<li><strong><code>main</code></strong>: 실제 운영(배포)되는 코드만 존재</li>
<li><strong><code>develop</code></strong>: 다음 배포를 위한 최신 개발 코드가 모임</li>
</ul>
<h3><strong>기능/릴리즈/핫픽스 브랜치</strong></h3>

브랜치 유형 | 네이밍 규칙 | 용도/설명
-- | -- | --
feature | feature/기능명 | 새로운 기능 개발 (develop에서 분기)
hotfix | hotfix/이슈명 | 운영 중 긴급 버그 수정(main에서 분기)


<h3>4.  <strong><code>.gitignore</code> 필수 항목</strong> 🔒</h3>
<h3>Backend (Spring Boot)</h3>
<pre><code># Java build output
target/
build/
out/
*.jar
*.war
*.ear

# IDE settings
.idea/
*.iml
*.ipr
*.iws
.vscode/
*.sw?

# OS generated files
.DS_Store
Thumbs.db

# Logs
*.log
logs/
log/
*.pid

# Environment &amp; secrets
.env
.env.*
*.env
*.yml

# Gradle
.gradle/
build/
!gradle/wrapper/gradle-wrapper.jar

# Test output
test-output/
coverage/
jacoco.exec

# Temporary files
*.tmp
*.swp
*.swo

# Others
node_modules/
</code></pre>
<hr>
<h2>✅ 클라우드 기반 CI/CD 파이프라인 설계 + Github Action</h2>
<ol>
<li>깃허브 액션 적용 → 자동으로 빌드 시작, 테스트 코드 전부 통과 시 PR 병합 가능
<ol>
<li>사전에 미리 빌드 확인, 도커 컨테이너로 배포 환경과 유사한 환경에서 테스트 권장</li>
</ol>
</li>
<li>초반에는 테스트 + 단순 자동 배포 적용 → 이후 무중단 배포로 변경 예정</li>
</ol>
<ul>
<li>main 브랜치 push 시 → CICD</li>
<li>develop 브랜치 PR 시 → CI</li>
</ul>
<!-- notionvc: 9ec48a52-2518-4939-9f3c-5629637fc979 --><!--EndFragment-->
</body>
</html>