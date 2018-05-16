Chris Donahue 외 'Synthesizing Audio with Generative Adversarial Networks' 논문에서 제의한 'waveGAN'을 구현해보자.
참고로 이미 저자는 Github에 Core algorithm을 구현해놓았다. (https://github.com/chrisdonahue/wavegan.git)

# WaveGAN Architecture 요약
Audio 데이터의 주파수 영역 스펙트럼을 대략적으로 도치(Inversion)시킨 뒤, 변형된 DCGAN 알고리즘을 적용한다. (SpecGAN)
단, DCGAN에서 (주로) 쓰이는 5x5 2차원 필터 대신 (1)*25 1차원 필터를 사용한다. 
Generator factor 2 => 4 & Discriminator stride 2 => 4 로 변경해서 사용한다. (나머지는 DCGAN과 동일)



