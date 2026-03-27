<script lang="ts">
 import { OrbitControls, RoundedBoxGeometry } from '@threlte/extras'
  import { T } from "@threlte/core";
  import { Box3, Box3Helper, Mesh } from "three";
  
  let helper: Box3Helper | undefined = $state();
  let mesh: Mesh | undefined = $state();
  let boundingBox: Box3 | undefined = $state();
</script>

{#if boundingBox}
<T.Box3 is={boundingBox}>
{#if helper}
<T.Box3Helper is={helper} />
{/if}
</T.Box3>
{/if}

<T.PerspectiveCamera
  makeDefault
  position={[5, 5, 5]}
>
  <OrbitControls enableDamping />
</T.PerspectiveCamera>

<T.Mesh
layers={0}
name="select"
renderOrder={1}
 oncreate={(ref)=>{
    ref.geometry.computeBoundingBox();    
    
    boundingBox = new Box3();
    boundingBox.setFromObject( ref, true );    
    helper = new Box3Helper( boundingBox, 'crimson' );
  }}
bind:ref={mesh}
>
 <RoundedBoxGeometry 
   smoothness={4}
   radius={.1}
   args={[0.5, 0.5, 0.5]} />   
     <T.MeshBasicMaterial {...{color: "red", transparent: true, opacity: .2}}/>

</T.Mesh>