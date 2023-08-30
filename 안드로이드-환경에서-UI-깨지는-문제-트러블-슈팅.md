# 모바일 UI 깨짐 문제 발생
 
같이 프로젝트를 진행한 팀원분이 핸드폰에서 서비스 사용하면 UI가 깨진다는 얘기를 해주셔서 확인해봤다.  
내 핸드폰은 IOS라서 문제를 못느끼고 있었는데, 안드로이드 os에서는 몇번 사용하면 UI가 깨진다는 것

<img src="https://github.com/green-pinetree/picnic-map/assets/81913106/2bea7228-e687-448b-8ac2-912a9d3c6e07" width= 200/>


크롬 개발자 도구에서 확인해봤더니 마찬가지로 깨지는 현상을 확인할 수 있었다.

![image](https://github.com/green-pinetree/picnic-map/assets/81913106/cff40d8b-4877-4de9-b9e5-eb41da2cf62f)

<br />

# 원인
모바일 환경에서 일정 횟수 이상 api요청을 보냈을 때 UI가 깨지는 것이었다.

혹시몰라 ios환경에서 다시 확인해보니, 중간에 한번씩 새로고침이 되는 것을 확인할 수 있었다.

Android os에서는 개발자 도구와 마찬가지로 UI가 깨졌고 IOS에서는 아래와 같이 문구가 뜨고 새로고침이 되었다.

<br />

|                                                  Android                                                   | IOS |
| :---------------------------------------------------------------------------------------------------------: | :----: |
| <img src="https://github.com/green-pinetree/picnic-map/assets/81913106/2bea7228-e687-448b-8ac2-912a9d3c6e07" width= 300/> | <img src="https://github.com/green-pinetree/picnic-map/assets/81913106/daabacec-44fb-4cf6-aa92-2c2600f0d5f8" width= 300/> |

<br />

보통 이런 경우는 JavaScript 실행 시간이 너무 오래 걸려서 브라우저가 응답이 없다고 판단하여 발생한다.

Performence 탭을 통해 memory를 체크해봤다.

![image](https://github.com/green-pinetree/picnic-map/assets/81913106/6e30104a-4408-4bc7-98c9-c0624a186e43)


보면 JS Heap 메모리와 Listener가 계속 증가하고 있다.

어떤 특정 이유 때문에 메모리가 가비지 컬렉팅 되지 않고 계속 쌓이고 있는 것이다.


<br />

# 해결 방법
이를 해결하기 위해 불필요한 리렌더링 최적화와 지도를 다시 그리는 로직을 수정했다.



기존에는 여러 코드의 관심사가 여기저기 산재되어 있어서 트러블 슈팅하기에도 불편하고 수정할때 이곳저곳 건드리다 보니 전역 상태 관리도 잘 안되고 불필요한 리렌더링도 많이 생긴 상황이었다.



때문에 코드 전체적인 리팩토링에 들어갔다.

<br />

```tsx
export default function Home() {
  const { id, search } = useQueryString();
  const { isGetLocation } = useUserLocation();
  const { isLoading } = usePlaceList();

  return (
    <Wrapper>
      {width > BREAK_POINT.mobile && <SideBar {...{ isLoading, isGetLocation }} />}
      {width <= BREAK_POINT.mobile && <Header mobile />}
      <Section>
        {width <= BREAK_POINT.mobile && <SearchContainer />}
        {!search && !id && <Filter />}
        {isGetLocation ? (
          <LoadingContainer>
            <Loading />
          </LoadingContainer>
        ) : (
          <Map />
        )}
      </Section>
      {width <= BREAK_POINT.mobile && (
        <Drawer isDetail={!!id}>
          {id ? <Detail /> : <PlaceList isLoading={isLoading || isGetLocation} mobile />}
        </Drawer>
      )}
    </Wrapper>
  );
}
```

<br />

처음 렌더링을 시작하면 id, search 쿼리 스트링 값을 가져오는 훅과

사용자 위치 정보를 가져오는 useUserLocation()훅

그리고 현재 렌더링할 장소목록을 가져오는 usePlaceList() 이렇게 세개의 훅으로 관심사 분리했다.



핵심은 usePlaceList 훅이다.

서비스를 보면, 처음 접속시 사용자 주변 장소 목록을 sidebar(모바일은 drawer)와 지도에 띄우고

검색시, 검색 관련 목록을 sidebar와 지도에 띄운다.



두개 기능의 응답 결과는 다르고 검색 api와 주변 장소 api는 분리되어 있으나, 같은 컴포넌트에서 렌더링된다.

따라서 placeList라는 전역 상태를 만들었고, 현재 검색 상태인지 유무에 따라 placeList를 업데이트하는 로직을 구현해주었다.

<br />

```tsx
export const usePlaceList = () => {
  const fetchPlaceList = useCallback(async () => {
    const data = await httpGet(주변 장소 목록 api);
    dispatch(addPlaceList(data.data));
  }, [min, max, typeFilter]);

  const fetchSearchList = useCallback(async () => {
    const data = await httpGet(검색 장소 목록 api);
    dispatch(addPlaceList(data.data));
  }, [search, latitude, longitude]);

  useEffect(() => {
    if (!latitude || !longitude) return;
    if (search) return;
    if (id && placeList.length !== 0) return;
    fetchPlaceList();
  }, [min, max, typeFilter, search]);

  useEffect(() => {
    if (!latitude || !longitude) return;
    if (!search) return;
    fetchSearchList();
  }, [search, latitude, longitude]);
  return { isLoading };
};
```

<br />

따라서 검색 이벤트 핸들러는 router.push로 쿼리스트링만 붙여줘도, search 값이 변경되면서 useEffect 콜백 함수가 트리거 되기 때문에 검색 목록을 새로 불러와 placeList에 업데이트한다.

<br />

```tsx
const searchHandler = () => {
    router.push({
      pathname: '/',
      query: { search: value },
    });
  };
```

<br />

이런식으로 필요없는 로직을 최대한 제거하고 side effect로 인한 리렌더링을 쉽게 확인 가능하도록 관심사를 분리했다.

이를 바탕으로 리렌더링 최적화를 진행했다.

또한 지도 중심 위치가 바뀔때 마다 계속해서 지도가 다시 그려지는 문제가 있었는데, 지도를 다시 그리지 않고 기존에 생성해준 지도 상태에서 center 위치만 업데이트 해주는 방식으로 변경했다.

<br />

```tsx
  useEffect(() => {
    if (!map) return;
    if (!center.latitude || !center.longitude) return;
    if (center.latitude === 0 || center.longitude === 0) return;
    setMarkers(markers.map((mark) => mark && mark.setMap(null)));
    const centerLocation = new naver.maps.LatLng(center.latitude, center.longitude);
    const mapOptions: naver.maps.MapOptions = {
      center: centerLocation,
      zoom: 17,
    };
    const mark = new naver.maps.Marker({
      position: centerLocation,
      map,
    });
    setMarkers([mark]);
    map.setOptions(mapOptions);
  }, [center]);
```


<br />

그 결과 메모리가 가비지 컬렉팅되는 것을 확인할 수 있었고, 모바일 환경에서의 오류도 해결되었다.

![image](https://github.com/green-pinetree/picnic-map/assets/81913106/40706a35-5183-4173-b841-d05e7b2d7133)
