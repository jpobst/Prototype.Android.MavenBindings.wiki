In general, our binding philosophy is to prefer generating _incomplete_ bindings that **compile**, versus _complete_ bindings that **do not compile**.  That is, if we don't think we can correctly bind a construct, it is omitted from the generated binding and left for the user to fix.  However, even this goal is hard to achieve, particularly around fulfilling interface contracts.

We have assembled a suite of 30 publicly available packages from a variety of publishers to examine the success rate and common failure points of "out of the box" binding tooling.  That is, no metadata or any fixes have been applied to these binding attempts.

#### Success rate: 50% (15/ 30)

| Package | Version | NET 7 Errors |
|-|-|-|
| androidx.recyclerview:recyclerview | 1.2.1 | 7 |
| com.afollestad.material-dialogs:core | 3.3.0 | 2 |
| com.airbnb.android:lottie | 5.2.0 | 20 |
| com.android.volley:volley | 1.2.1 | 13 |
| com.facebook.android:facebook-bolts | 14.1.1 | 0 |
| com.facebook.fresco:fbcore | 2.6.0 | 4 |
| com.facebook.soloader:soloader | 0.10.4 | 0 |
| com.github.bumptech.glide:gifdecoder | 4.13.2 | 0 |
| com.github.bumptech.glide:glide | 4.13.2 | 73 |
| com.github.bumptech.glide:okhttp3-integration | 4.13.2 | 2 |
| com.google.android.exoplayer:exoplayer-common | 2.18.1 | 5 |
| com.google.android.gms:play-services-location | 20.0.0 | 0 |
| com.google.android.material:material | 1.6.1 | generator crash |
| com.google.code.gson:gson | 2.9.1 | 11 |
| com.google.firebase:firebase-messaging | 23.0.8 | 2 | 
| com.jakewharton:butterknife | 10.2.3 | 0 |
| com.jakewharton.timber:timber | 5.0.1 | 0 |
| com.squareup.okhttp3:okhttp | 4.10.0 | 3 |
| com.squareup.okio:okio-jvm | 3.0.0 | 28 |
| com.squareup.picasso:picasso | 2.8 | 0 |
| com.tencent.mm.opensdk:wechat-sdk-android-without-mta | 6.8.0 | 2 |
| de.hdodenhof:circleimageview | 3.1.0 | 0 |
| dev.chrisbanes.snapper:snapper | 0.3.0 | 0 |
| io.reactivex.rxjava3:rxandroid | 3.0.0 | 0 |
| jp.wasabeef:glide-transformations | 4.3.0 | 0 |
| me.drakeet.multitype:multitype | 3.5.0 | 0 |
| org.greenrobot:eventbus | 3.3.1 | 0 |
| org.jetbrains.kotlin:kotlin-stdlib | 1.8.0 | 201 |
| org.reactivestreams:reactive-streams | 1.0.4 | 0 |
| pub.devrel:easypermissions | 3.0.0 | 0 |