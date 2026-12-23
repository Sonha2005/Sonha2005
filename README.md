<svg xmlns="http://www.w3.org/2000/svg"
     width="960" height="220" viewBox="0 0 960 220">

  <defs>
    <!-- Màu nền -->
    <linearGradient id="background" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#09151B"/>
      <stop offset="50%" stop-color="#0D1117"/>
      <stop offset="100%" stop-color="#10221F"/>
    </linearGradient>

    <!-- Ánh sáng nhẹ quanh chữ -->
    <filter id="glow" x="-30%" y="-100%" width="160%" height="300%">
      <feGaussianBlur stdDeviation="3" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>

    <!-- Hiệu ứng chữ xuất hiện từ trái sang phải -->
    <clipPath id="reveal">
      <rect x="75" y="60" width="0" height="100">
        <animate
          attributeName="width"
          values="0;810;810;0"
          keyTimes="0;0.6;0.9;1"
          dur="9s"
          repeatCount="indefinite"/>
      </rect>
    </clipPath>
  </defs>

  <!-- Nền -->
  <rect width="960" height="220" rx="14" fill="url(#background)"/>

  <!-- Các ngôi sao: sáng lên và mờ đi với nhịp riêng -->
  <g fill="#B9FFE7">

    <circle cx="35" cy="35" r="1.5">
      <animate attributeName="opacity" values="0.15;1;0.15" dur="4.2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="82" cy="78" r="2">
      <animate attributeName="opacity" values="0.1;0.9;0.1" dur="5.4s" begin="-2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="130" cy="28" r="1.3">
      <animate attributeName="opacity" values="0.2;1;0.2" dur="3.8s" begin="-1s" repeatCount="indefinite"/>
    </circle>
    <circle cx="185" cy="55" r="1.8">
      <animate attributeName="opacity" values="0.1;0.9;0.1" dur="6s" begin="-3s" repeatCount="indefinite"/>
    </circle>
    <circle cx="235" cy="22" r="1.2">
      <animate attributeName="opacity" values="0.15;0.9;0.15" dur="4.7s" begin="-2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="290" cy="67" r="1.5">
      <animate attributeName="opacity" values="0.1;0.8;0.1" dur="5.1s" begin="-1s" repeatCount="indefinite"/>
    </circle>
    <circle cx="340" cy="32" r="2">
      <animate attributeName="opacity" values="0.1;1;0.1" dur="6.2s" begin="-4s" repeatCount="indefinite"/>
    </circle>
    <circle cx="395" cy="55" r="1.2">
      <animate attributeName="opacity" values="0.2;0.9;0.2" dur="4.4s" begin="-2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="450" cy="20" r="1.7">
      <animate attributeName="opacity" values="0.1;1;0.1" dur="5.8s" begin="-3s" repeatCount="indefinite"/>
    </circle>
    <circle cx="510" cy="50" r="1.1">
      <animate attributeName="opacity" values="0.2;0.9;0.2" dur="3.9s" begin="-1s" repeatCount="indefinite"/>
    </circle>
    <circle cx="560" cy="26" r="1.8">
      <animate attributeName="opacity" values="0.1;1;0.1" dur="5.2s" begin="-3s" repeatCount="indefinite"/>
    </circle>
    <circle cx="615" cy="64" r="1.3">
      <animate attributeName="opacity" values="0.15;0.9;0.15" dur="4.6s" begin="-2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="680" cy="32" r="1.6">
      <animate attributeName="opacity" values="0.1;1;0.1" dur="6.3s" begin="-4s" repeatCount="indefinite"/>
    </circle>
    <circle cx="735" cy="58" r="1.2">
      <animate attributeName="opacity" values="0.1;0.9;0.1" dur="4.1s" begin="-1s" repeatCount="indefinite"/>
    </circle>
    <circle cx="790" cy="22" r="2">
      <animate attributeName="opacity" values="0.15;1;0.15" dur="5.5s" begin="-3s" repeatCount="indefinite"/>
    </circle>
    <circle cx="845" cy="65" r="1.4">
      <animate attributeName="opacity" values="0.1;0.9;0.1" dur="4.8s" begin="-2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="920" cy="35" r="1.8">
      <animate attributeName="opacity" values="0.1;1;0.1" dur="6s" begin="-4s" repeatCount="indefinite"/>
    </circle>

    <circle cx="55" cy="175" r="1.7">
      <animate attributeName="opacity" values="0.1;1;0.1" dur="5.3s" begin="-2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="115" cy="145" r="1.2">
      <animate attributeName="opacity" values="0.2;0.9;0.2" dur="4.5s" begin="-1s" repeatCount="indefinite"/>
    </circle>
    <circle cx="170" cy="195" r="1.6">
      <animate attributeName="opacity" values="0.1;1;0.1" dur="6.1s" begin="-3s" repeatCount="indefinite"/>
    </circle>
    <circle cx="225" cy="165" r="1.2">
      <animate attributeName="opacity" values="0.1;0.8;0.1" dur="4s" begin="-2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="280" cy="200" r="1.8">
      <animate attributeName="opacity" values="0.1;1;0.1" dur="5.6s" begin="-4s" repeatCount="indefinite"/>
    </circle>
    <circle cx="350" cy="170" r="1.3">
      <animate attributeName="opacity" values="0.15;0.9;0.15" dur="4.8s" begin="-1s" repeatCount="indefinite"/>
    </circle>
    <circle cx="410" cy="195" r="1.6">
      <animate attributeName="opacity" values="0.1;1;0.1" dur="6.4s" begin="-3s" repeatCount="indefinite"/>
    </circle>
    <circle cx="475" cy="160" r="1.2">
      <animate attributeName="opacity" values="0.2;0.9;0.2" dur="4.2s" begin="-2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="535" cy="195" r="1.9">
      <animate attributeName="opacity" values="0.1;1;0.1" dur="5.9s" begin="-4s" repeatCount="indefinite"/>
    </circle>
    <circle cx="600" cy="165" r="1.3">
      <animate attributeName="opacity" values="0.15;0.9;0.15" dur="4.6s" begin="-1s" repeatCount="indefinite"/>
    </circle>
    <circle cx="660" cy="200" r="1.8">
      <animate attributeName="opacity" values="0.1;1;0.1" dur="5.4s" begin="-3s" repeatCount="indefinite"/>
    </circle>
    <circle cx="720" cy="165" r="1.2">
      <animate attributeName="opacity" values="0.1;0.9;0.1" dur="4.3s" begin="-2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="780" cy="195" r="1.6">
      <animate attributeName="opacity" values="0.1;1;0.1" dur="6.2s" begin="-4s" repeatCount="indefinite"/>
    </circle>
    <circle cx="840" cy="155" r="1.3">
      <animate attributeName="opacity" values="0.2;0.9;0.2" dur="4.7s" begin="-1s" repeatCount="indefinite"/>
    </circle>
    <circle cx="905" cy="190" r="2">
      <animate attributeName="opacity" values="0.1;1;0.1" dur="5.7s" begin="-3s" repeatCount="indefinite"/>
    </circle>
    <circle cx="930" cy="130" r="1.2">
      <animate attributeName="opacity" values="0.1;0.8;0.1" dur="4.9s" begin="-2s" repeatCount="indefinite"/>
    </circle>

  </g>

  <!-- Dòng chữ duy nhất -->
  <g clip-path="url(#reveal)">
    <text
      x="480"
      y="126"
      text-anchor="middle"
      font-family="Consolas, 'Courier New', monospace"
      font-size="43"
      font-weight="bold"
      letter-spacing="2"
      fill="#98FFCC"
      filter="url(#glow)">
      MECHATRONIC ENGINEERING
    </text>
  </g>

</svg>
