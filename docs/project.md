###  工程创建与打包



#### 1.工程创建

**工程创建需要安装node环境，请自行到[csdn](https://blog.csdn.net)搜索教程安装**

###### 在终端中输入以下命令创建工程
```bash
npm create vue@latest
```

根据提示完成项目的创建

![image-20250822125120724](https://gitee.com/roy-123/image/raw/master/20250822125120793.png)

#### 2.工程打包

进入项目目录下，找到 **vite.config.js**  文件，复制以下内容到 **vite.config.js** 文件中，**注意将文件中的有关日期改成项目的开发日期**，方便管理
```javascript
import { fileURLToPath, URL } from 'node:url'
import { terser } from 'rollup-plugin-terser';
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
// import vueDevTools from 'vite-plugin-vue-devtools'

// https://vitejs.dev/config/
export default defineConfig({
  server: {
    host: '0.0.0.0',
    cors: true
  },
  plugins: [
    vue(),
    // vueDevTools(),  // 调试插件 Vue DevTools 

  ],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url))
    }
  },
  build: {
    sourcemap: true,
    rollupOptions: {
      output: {
        manualChunks: () => 'everything.js', // 将所有JavaScript合并到一个文件
        plugins: [terser()], // 使用terser插件进行代码压缩
        entryFileNames: `static/js/2025/08/22/[name].[hash].js`,
        chunkFileNames: `static/js/2025/08/22/[name].[hash].js`,
        assetFileNames: (assetInfo) => {
          const fileName = assetInfo.name;

          // 检查CSS文件
          if (fileName.endsWith('.css')) {
            return 'static/css/2025/08/22/[name].[hash].css';
          }

          // 检查图片文件
          const imageExtensions = ['.jpg', '.jpeg', '.png', '.gif', '.svg', '.ico'];
          if (imageExtensions.some(ext => fileName.endsWith(ext))) {
            return 'static/images/2025/08/22/[name].[hash][ext]';
          }

          // 默认路径
          return 'assets/[name].[hash][ext]';
        }

      }
    },
    cssCodeSplit: false, // 确保CSS也合并到一个文件
    assetsDir: '' // 空表示不使用额外目录
  }
})
```
###### 安装 **terser** 压缩工具
``` bash
# demo 为项目文件夹名
cd demo
# 安装 terser
npm install rollup-plugin-terser --save-dev
```

![image-20250822135114904](https://gitee.com/roy-123/image/raw/master/20250822135114961.png)


###### 项目打包

``` bash
npm run build
```

![image-20250822140828713](https://gitee.com/roy-123/image/raw/master/20250822140828776.png)

项目文件夹下会生成 **dist** 文件夹，里面就是打包后的文件了。

![image-20250822141034126](https://gitee.com/roy-123/image/raw/master/20250822141034184.png)
