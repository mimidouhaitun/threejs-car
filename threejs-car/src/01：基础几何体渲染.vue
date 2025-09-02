<script setup lang="ts">
import * as Three from 'three'

//1.创建场景、相机、渲染器
const scene = new Three.Scene()
const camera = new Three.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000)
//纵深
camera.position.z = 2
const renderer=new Three.WebGLRenderer()
renderer.setSize(window.innerWidth, window.innerHeight)
document.body.appendChild(renderer.domElement)

//2.创建立方体，并把它加入到场景中
const cubeGeometry = new Three.BoxGeometry(1, 1, 1)
const cubeMaterial = new Three.MeshBasicMaterial({ color: 0x00ff00 })
const cube = new Three.Mesh(cubeGeometry, cubeMaterial)
scene.add(cube)
//3.渲染场景
function animate() {
  requestAnimationFrame(animate)
  cube.rotation.x += 0.01
  cube.rotation.y += 0.01
  renderer.render(scene, camera)
}
animate()

</script>

<template>
  
</template>

<style scoped>

</style>
