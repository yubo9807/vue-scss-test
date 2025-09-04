<template>
  <div class="wrap">hello</div>
</template>

<!-- 外部引入报错 -->
<style lang="scss" scoped>
@use './app.scss';
</style>

<!-- 直接使用是可以的 -->
<style lang="scss" scoped>
// @include utils.mediaSmall{
//   .wrap{
//     color: blue;
//   }
// }
</style>
