# You can replace elfs, but can you recreate elf spirit?


import random
import textwrap


DATA = {
    'tasks': {
        'yaps': False,
        'trees': True,
        'pressents': True
    },
    'yaps': [
        'Healthy diet is elfy diet.. Candies only!',
        'Lets replace all letters with "e" and call it the elfabet!',
        'All I want for Xmas is... Eww! Python? Ton of pies please!',
        'Eiffel tower could be reused to make smol elfel towers for every kid in the world!',
        'If elephants would be as smol as an ant then we elfs could ride those elf-ants!',
        'I must believe in something, so I\'ll make my elf believe it. You take my elf, you take my elf control. Oh-oh-oh, oh-oh-oh!'
    ],
    'trees': ['>>>', '<<<', '>>-', '---', '>>', '<<', '~~~'],
    'pressents': ['candy', 'elfel', 'candle']
}


def decorate(this):
    '''
    Set up mood!
    '''
    def add_snow(*args, **kwargs):
        return '\n*\n{}'.format(this(*args, **kwargs))
    return add_snow


class Elfo:
    def __init__(elf, data):
        '''
        Elf duties with xmas thingies.
        '''
        elf._tasks = data.get('tasks', {})
        elf._yaps = data.get('yaps', [])
        elf._trees = data.get('trees', [])
        elf._pressents = data.get('pressents', [])
        elf._forest = []
        elf._bag = []
        
    @decorate
    def tree_prep(elf, tree):
        '''
        Orients xmas tree vertically. Or makes an xmas wreath. 
        '''
        result = ''
        for section in tree:
            if section == '>':
                result += '^\n'
        return result if len(result)>0 else '@\n'
    
    def pressent_wrap(elf, pressent):
        '''
        When elfs at packing uses all the paper and no logic...
        '''
        pressent_wrapped = textwrap.shorten(
            f'>[{pressent} EXTRA FLUFF',
            width = len(pressent) + 4,
            placeholder=']<',
        )
        return pressent_wrapped
    
    def do_something(elf):
        '''
        Sometimes elfs work, although most ofthen just yap.
        '''
        if elf._tasks and isinstance(elf._tasks, dict) and len(elf._tasks) > 0:
            
                if elf._tasks.get('trees'):
                    for tree in elf._trees:
                        print('tree prep: {t}'.format(t=tree))
                        tree_result = elf.tree_prep(tree)
                        elf._forest.append(tree_result)
                        print(tree_result)
    
                if elf._tasks.get('pressents'):
                    for pressent in elf._pressents:
                        pressent_wrapped = elf.pressent_wrap(pressent)
                        elf._bag.append(pressent_wrapped)
                        print(pressent_wrapped)
                    
        if elf._tasks.get('yaps'):
            yap = elf._yaps[random.randrange(0, len(elf._yaps))]
            print('\nElf: {y}'.format(y=yap.upper()))
        else:
            yap = elf._yaps[random.randrange(0, len(elf._yaps))]
            print('\nElf: {y}'.format(y=yap))


# TEST
if __name__ == '__main__':
    
    alpha_elf = Elfo(DATA)
    alpha_elf.do_something()
