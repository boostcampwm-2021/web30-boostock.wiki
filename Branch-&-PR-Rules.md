# Branch Strategy (Git-flow)
![hansome branch strategy](https://user-images.githubusercontent.com/20095859/138670346-699993ec-07bd-49f5-8b91-c3c13418029f.jpg) 
- 참고자료 : [링크](https://techblog.woowahan.com/2553/)
- 각자 구현할 항목에 대한 브랜치를 upstream/develop 브랜치에서부터 분기하여 구현한다.
- upstream/develop에 작업한 내용은 배포 시점에 master 브랜치로 병합한다.
- PR은 rebase & merge 방식으로 병합한다.
- upstream/develop이 merge가 되었을 경우 자신의 브랜치를 upstream/develop기준으로 rebase한다.

# Git Commit Convention
[깃 스타일가이드](https://udacity.github.io/git-styleguide/)
- 유다시티에서 제공한 커밋 스타일 가이드를 활용한다.
- 관련 이슈 번호를 커밋에 포함한다.