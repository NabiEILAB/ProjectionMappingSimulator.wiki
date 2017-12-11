## 쉐이더와 프로젝션 맵핑  
비디오 영상 텍스쳐를 3D 모델링의 어느 부분에 텍스쳐링을 할지  
연산을 해주는 쉐이더를 통해 프로젝션 맵핑을 구현하였다.  

### 개념  
[[https://github.com/NabiEILAB/ProjectorSimulator/blob/master/wiki/ShaderProgramming/screenshot01.png]]  
openFrameworks 자체적으로 OpenGL과 GLSL 쉐이더 언어를 제공한다.  
제공되는 GLSL 기반의 쉐이더 파일을 작성하여 본 코드내에서  
상단의 그림과 같이 빔 프로젝터와 3D 모델링의 정보를 쉐이더 파일내에서  
이용하여 비디오 텍스쳐가 입혀질 위치를 결정하여 가상공간에서 프로젝션 맵핑을 구현하였다.  
쉐이더는 크게 3가지의 기법을 혼합하여 작성하였다.  
- Projective Texturing 쉐이더  
- Shadow Mapping 쉐이더  
- Point Lighting 쉐이더  

쉐이더 파일이 존재하는곳은 다음과 같다.  
- (프로젝트 디렉토리)/bin/data/TextureProjection.vert  
- (프로젝트 디렉토리)/bin/data/TextureProjection.frag  
- (프로젝트 디렉토리)/bin/data/DepthStoring.vert  
- (프로젝트 디렉토리)/bin/data/DepthStoring.frag  
그 외의 쉐이더 파일은 프로젝션 맵핑이 아닌 단순한 광원 연산만을 해준다.  

### Projective Texturing 쉐이더  
[[https://github.com/NabiEILAB/ProjectorSimulator/blob/master/wiki/ShaderProgramming/screenshot02.png]]  
링크 9.3 참조(http://developer.download.nvidia.com/CgTutorial/cg_tutorial_chapter09.html)  
Projective Texturing은 상단의 그림처럼 마치 빔 프로젝터를 이용하여  
물체에 비춘것과 같이 텍스쳐 좌표를 연산해주는 쉐이더 기법이다.  
프로젝션 맵핑이라는 개념에 가장 핵심적인 형태로 연산을 해주는 중요한 연산을 담당하였다.  

[[https://github.com/NabiEILAB/ProjectorSimulator/blob/master/wiki/ShaderProgramming/screenshot03.png]]  
Projective Texturing의 공식과 같은 연산이 쉐이더 내에서 이루어지면  
텍스쳐가 최종적으로 입혀질 좌표인 s,t,r,q를 얻어낼 수 있다. 이를 얻어내기 위해  
5가지의 행렬이 필요하다. Modelign Matrix와 x,y,z,w는 3D 모델링 자체적으로 쉽게 구할 수 있다.  
그러나 나머지 3가지의 행렬은 빔 프로젝터 오브젝트의 정보를 토대로 직접 연산하여야 한다.  

#### Light View(look at) 행렬  
[[https://github.com/NabiEILAB/ProjectorSimulator/blob/master/wiki/ShaderProgramming/screenshot04.png]]  
openFrameworks 자체적으로 Look at 행렬을 연산해주는 makeLookAtViewMatrix()라는 함수가 존재한다.  
해당 함수의 파라미터로 3가지의 ofVec3f 형태의 3가지의 좌표정보가 필요하다.  
- projectorPos  
  빔 프로젝터의 현재 좌표위치  
- projectorTarget  
  빔 프로젝터가 바라보는 직선상의 임의의 좌표  
- projectorUp  
  빔 프로젝터의 위,아래 개념이 어떤 방향인지 알려주는 벡터  

#### Light Frustum(projection) 행렬  
[[https://github.com/NabiEILAB/ProjectorSimulator/blob/master/wiki/ShaderProgramming/screenshot05.png]]  
openFrameworks 자체적으로 Perspective 성격의 행렬인 projection 행렬을 연산해주는 newPerspectiveMatrix()라는 함수가 존재한다.  
해당 함수의 파라미터로 4가지의 정보가 필요하다.  
- fov  
  Field of view 혹은 Angle of view의 의미로 본 프로그램에서는  
  빔 프로젝터가 투사할 영상의 크기를 의미한다.  
  2 x atan(영상의 세로길이 / (2 x 빔 프로젝터와 최대 투사영역과의 거리)) x RAD2DEG라는 공식으로 얻을 수 있다.  
- aspect  
  영상의 종횡비를 의미한다.  
  (영상의 가로/영상의 세로)  
- distance / 1000  
  빔 프로젝터와 최대 투사영역과의 거리(-3000과 빔 프로젝터의 z값의 차)를 단순히 1000으로 나눈 값  
- distance  
  빔 프로젝터와 최대 투사영역과의 거리(-3000과 빔 프로젝터의 z값의 차)  

#### bias 행렬  
[[https://github.com/NabiEILAB/ProjectorSimulator/blob/master/wiki/ShaderProgramming/screenshot06.png]]  
연산 결과값을 0 ~ 1사이로 정규화시켜주는 행렬로 단순히 0.5씩 scale하고 0.5씩 translate하는
매우 간단한 행렬이다. 그러나 openFrameworks 자체적인 설계로 인해 공식과는 약간의 차이가 있다.
- y좌표 scale을 0.5가 아닌 -0.5로 한다.  
  openFrameworks는 좌표의 시작점이 좌측 하단이기 때문(원래 공식은 좌측상단 기준)  
- 추가적으로 x좌표를 영상의 가로(width)만큼 y좌표를 영상의 세로(heigh)만큼 scale 해준다.  
  영상이 계속 빔 프로젝터가 바라보는 위치로 고정시켜주기 위함  

[[https://github.com/NabiEILAB/ProjectorSimulator/blob/master/wiki/ShaderProgramming/screenshot07.png]]  
구해낸 모든 행렬을 곱한 projectorMatrix를 쉐이더로 넘기면 된다.  

[[https://github.com/NabiEILAB/ProjectorSimulator/blob/master/wiki/ShaderProgramming/screenshot08.png]]  
그림과 같이 프로젝터의 위치로부터 모델링과의 위치관계를 고려해  
마치 빔 프로젝터를 통해 영상을 투사한것 같은 결과를 나타내게 된다.  
그러나, 영상이 입혀져선 안되는 위치의 경우도 그대로 입혀지는 문제로 인해  
Projective Texturing 만으로는 올바른 결과를 나타낼 수 없다.  

### Shadow Mapping 쉐이더  
앞서 Projective Texturing 만으로는 프로젝터가 바라보는 위치의 모델링의 모든 텍스쳐좌표에  
영상 텍스쳐를 입힌다는 단점이 있다. 이를 해결하기 위해 모델링의 모든 텍스쳐 좌표의 z값들을 비교하여  
그림자 영역과 텍스쳐 영역으로 판별해주는 Shadow Mapping 기법을 이용한다.  

### Point Lighting 쉐이더  
### 그 외 쉐이더  