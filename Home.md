1. dagger는 최신 버전 2.19버전보다 낮은 2.16버전을 사용해야 빌드 에러가 나지 않는다.
2. 
concatArray(
       photoDao.getPhotos().subscribeOn(Schedules.io()), 
       getPhotosFromApi().ssubscribeOn(Schedules.io()))
이렇게 사용하는 것이 thread가 따로 실행되면서 그나마 순서가 보장된다.

네트워크가 로컬 file io보다 빠른경우 thread는 따로 실행되지만 concatArrayEager를 사용하면 순서가 보장되지 않는다.  