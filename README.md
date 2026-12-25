moot-script

            import time
            import tkinter as tk
            from PIL import Image, ImageTk
            import mss
            from screeninfo import get_monitors
            
            FREEZE_AFTER_SECONDS = 10  # Через сколько секунд заморозить
            
            def main():
                monitors = get_monitors()
                if len(monitors) < 2:
                    print("ОШИБКА: Не найден второй (виртуальный) монитор!")
                    print("Установи Virtual Display Driver и включи режим 'Расширить экраны' (Win + P).")
                    return
            
                
                main_mon = next((m for m in monitors if m.is_primary), monitors[0])
                virt_mon = next((m for m in monitors if m != main_mon), monitors[1])
            
                root = tk.Tk()
                root.overrideredirect(True)
                
                root.geometry(f"{virt_mon.width}x{virt_mon.height}+{virt_mon.x}+{virt_mon.y}")
                root.attributes("-topmost", True)
            
                label = tk.Label(root, borderwidth=0)
                label.pack(fill="both", expand=True)
            
                sct = mss.mss()
                capture_area = {
                    "top": main_mon.y,
                    "left": main_mon.x,
                    "width": main_mon.width,
                    "height": main_mon.height,
                }
            
                start_time = time.time()
                frozen = False
                print(f"Трансляция на Экран 2 запущена. Заморозка через {FREEZE_AFTER_SECONDS} сек...")
                print("Чтобы закрыть — нажми Ctrl+C в этом окне.")
            
                def update_frame():
                    nonlocal frozen
                    if frozen:
                        return
            
                    if time.time() - start_time >= FREEZE_AFTER_SECONDS:
                        frozen = True
                        print("ЗАМОРОЗКА ВКЛЮЧЕНА! На Экране 2 теперь стоп-кадр.")
                        return
            
                    
                    raw = sct.grab(capture_area)
                    img = Image.frombytes("RGB", raw.size, raw.bgra, "raw", "BGRX")
                    if img.size != (virt_mon.width, virt_mon.height):
                        img = img.resize((virt_mon.width, virt_mon.height), Image.NEAREST)
            
                    photo = ImageTk.PhotoImage(img)
                    label.config(image=photo)
                    label.image = photo
            
                    
                    root.after(50, update_frame)
            
                update_frame()
                root.mainloop()
            if __name__ == "__main__":
                main()