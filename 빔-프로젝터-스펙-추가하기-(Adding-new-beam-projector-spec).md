## 빔 프로젝터 스펙 (Beam projector spec)  
[[https://github.com/NabiEILAB/ProjectionMappingSimulator/blob/master/wiki/AddingSpec/screenshot01.png]]  
본 시뮬레이션 프로그램에서는 실제 이용되고 있는 빔 프로젝터와  
동일한 성능으로 시뮬레이션을 할 수 있는 기능을 지원한다.  
사용자는 원하는 빔 프로젝터 모델을 골라서 시뮬레이션에 이용할 수 있지만  
현재는 20개 정도만 모아둔 상태이다.  

## 스펙 리스트 txt파일 수정 (Modifying spec list txt file)  
[[https://github.com/NabiEILAB/ProjectionMappingSimulator/blob/master/wiki/AddingSpec/screenshot02.png]]  
(프로젝트 폴더명)/bin/data/Spec 디렉토리를 보면  
projector_spec_list라는 txt파일이 있다.  
해당 파일을 프로그램이 읽어와서 빔 프로젝터 스펙을 설정해준다.  
파일의 1줄당 1개의 모델의 스펙을 정의하고 있으며 그 내용은 다음의 순서를 따른다.  
제조사명,모델명,기준거리(Distance),기준너비(Width),기준높이(Height)  

[[https://github.com/NabiEILAB/ProjectionMappingSimulator/blob/master/wiki/AddingSpec/screenshot03.png]]  
만일 원하는 빔 프로젝터 모델이 존재하지 않는다면 상단의 이미지와 같이  
사용자가 임의로 txt파일만 수정한다면 프로그램에서 이용해볼 수 있다.  
이미지는 Sony의 VPL_FHZ700LW라는 모델을 추가하는 과정이다.  
링크 - (http://www.projectorcentral.com/Sony-VPL-FHZ700L-projection-calculator-pro.htm)  
링크의 홈페이지에 나온대로 16:10 영상을 650cm 거리에서 602 x 376으로 투사한다는 스펙정보를  
txt파일에 양식에 맞게 적어놓으면 된다.  
양식 : Sony,VPL-FHZ700LW,650,602,376  

