<h3>브랜치 전략</h3>
<blockquote>
<p>Git-Flow 전략 수립</p>
</blockquote>

branch | 내용
-- | --
main | product 배포 브랜치
dev | develop 병합 브랜치
feat | Issue 단위 브랜치

<h3>브랜치명</h3>
<blockquote>
<p>양식
prefix/#{이슈번호}-{기능 이름}</p>
</blockquote>

prefix | 내용
-- | --
feat | 기능 개발
perf | 성능 개선
bugfix | 버그 수정
refactor | 리팩토링
release | 릴리즈 준비
hotfix | 핫픽스

<h3>커밋 메시지</h3>
<blockquote>
<p>양식
prefix/#{이슈번호} {커밋 메시지}</p>
</blockquote>

prefix | 메시지 내용
-- | --
add | 새 파일 추가
feat | 새 기능 추가
fix | 버그 수정
perf | 성능 개선
docs | 문서 수정
style | 코드 포메팅, 세미콜론 누락, 코드 자체 변경 없음
refactor | 코드 리팩토링
chore | 패키지 매니저 변경
design | UI 관련 추가 또는 변경
comment | 주석 추가 또는 변경
rename | 파일 / 폴더명 변경 또는 이동
remove | 파일 삭제
!BREAKING_CHANGE | 대규모 API 변경
!HOTFIX | 핫픽스

<hr>
<h2>Kanban</h2>
<h3>BACKLOG</h3>
<ul>
<li>이슈로 등록된 작업입니다.</li>
</ul>
<h3>READY</h3>
<ul>
<li>할당 및 배정된 작업입니다.</li>
</ul>
<h3>IN-PROGRESS</h3>
<ul>
<li>진행중인 작업입니다.</li>
</ul>
<h3>DONE</h3>
<ul>
<li>완료된 작업입니다.</li>
</ul>
