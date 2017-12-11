## 쉐이더와 프로젝션 맵핑  
비디오 영상 텍스쳐를 3D 모델링의 어느 부분에 텍스쳐링을 할지  
연산을 해주는 쉐이더를 통해 프로젝션 맵핑을 구현하였다.  

### 개념  
screenshot01 - 쉐이더를 이용하여 렌더링하는 개요그림  
openFrameworks 자체적으로 OpenGL과 GLSL 쉐이더 언어를 제공한다.  
제공되는 GLSL 기반의 쉐이더 파일을 작성하여 본 코드내에서  
상단의 그림과 같이 빔 프로젝터와 3D 모델링의 정보를 쉐이더 파일내에서  
이용하여 비디오 텍스쳐가 입혀질 위치를 결정하여 가상공간에서 프로젝션 맵핑을 구현하였다.  
쉐이더는 크게 3가지의 기법을 혼합하여 작성하였다.
- Projective Texturing 쉐이더
- Shadow Mapping 쉐이더
- Point Lighting 쉐이더

### Projective Texturing 쉐이더  
screenshot02 - 투영 텍스쳐 맵핑 그림  
링크 9.3 참조(http://developer.download.nvidia.com/CgTutorial/cg_tutorial_chapter09.html)  
Projective Texturing은 상단의 그림처럼 마치 빔 프로젝터를 이용하여  
물체에 비춘것과 같이 텍스쳐 좌표를 연산해주는 쉐이더 기법이다.  
프로젝션 맵핑이라는 개념에 가장 핵심적인 형태로 연산을 해주는 중요한 연산을 담당하였다.  
screenshot03 - 투영 텍스쳐 맵핑 공식 개요  
Projective Texturing의 공식과 같은 연산이 쉐이더 내에서 이루어지면  
텍스쳐가 최종적으로 입혀질 좌표인 s,t,r,q를 얻어낼 수 있다. 이를 얻어내기 위해  
5가지의 행렬이 필요하다. Modelign Matrix와 x,y,z,w는 3D 모델링 자체적으로 쉽게 구할 수 있다.
그러나 나머지 3가지의 행렬은 빔 프로젝터 오브젝트의 정보를 토대로 직접 연산하여야 한다.
#### Light View(look at) 행렬  
screenshot04 - 코드사진  
openFrameworks 자체적으로 Look at 행렬을 연산해주는 makeLookAtViewMatrix()라는 함수가 존재한다.  
본 함수의 파라미터로 3가지의 ofVec3f 형태의 3가지의 좌표정보가 필요하다.  
- projectorPos  
  빔 프로젝터의 현재 좌표위치  
- projectorTarget  
  빔 프로젝터가 바라보는 직선상의 임의의 좌표  
- projectorUp  
  빔 프로젝터의 위,아래 개념이 어떤 방향인지 알려주는 벡터  
#### Light Frustum(projection) 행렬  
screenshot05 - 코드사진  
openFrameworks 자체적으로 Perspective 성격의 행렬인 projection 행렬을 연산해주는 newPerspectiveMatrix()라는 함수가 존재한다.  

#### bias 행렬
### Shadow Mapping 쉐이더  
### Point Lighting 쉐이더  
### 그 외 쉐이더  