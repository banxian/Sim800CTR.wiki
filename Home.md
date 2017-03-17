Welcome to the Sim800CTR wiki!
building environment:
RVCT 4.1 for Nintendo,
omake,
CTR SDK 4.2.8
CTR SDK 4.2.7 Sample
place Sim800 project into SampleDemos\fs folder,
and cd sim800 do omake.
before all you may increase texture limitation in demo library:
SampleDemos\common\include\demo\Render\demo_RenderSystemDrawing.h(41):     const u32 MAX_TEXTURED_TRIANGLES_NUM = 64 + 40;